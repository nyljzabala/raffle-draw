<script setup>
import { ref, computed } from 'vue'
import * as XLSX from 'xlsx'
import raffle from '../data/raffle.json'

const TARGET_DEPARTMENT = 'IT Division'

const itemModules = import.meta.glob('../data/items.json', {
  eager: true,
  import: 'default',
})
const optionalItems = Object.values(itemModules)[0]
const itemsPool = Array.isArray(optionalItems) && optionalItems.length > 0 ? optionalItems : null

const employees = raffle.employees
const prizes = raffle.prizes

const assigned = ref({})
const drawOrder = ref(employees.map((employee) => employee.id))
const hasRun = ref(false)

const orderedEmployees = computed(() =>
  drawOrder.value.map((id) => employees.find((employee) => employee.id === id)).filter(Boolean),
)

function shuffle(items) {
  const copy = [...items]
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[copy[i], copy[j]] = [copy[j], copy[i]]
  }
  return copy
}

function randomize() {
  const next = {}

  if (itemsPool) {
    const targetEmployees = shuffle(
      employees.filter((employee) => employee.department === TARGET_DEPARTMENT),
    )
    const otherEmployees = shuffle(
      employees.filter((employee) => employee.department !== TARGET_DEPARTMENT),
    )
    const remainingPrizes = [...prizes]
    const shuffledItems = shuffle(itemsPool)
    const assignedItems = []

    for (const item of shuffledItems) {
      if (assignedItems.length >= targetEmployees.length) break

      const matchIndex = remainingPrizes.findIndex((prize) => prize.name === item.name)

      if (matchIndex !== -1) {
        remainingPrizes.splice(matchIndex, 1)
        assignedItems.push(item)
      }
    }

    targetEmployees.slice(0, assignedItems.length).forEach((employee, index) => {
      next[employee.id] = assignedItems[index]
    })

    const prizeRecipients = shuffle([
      ...targetEmployees.filter((employee) => !next[employee.id]),
      ...otherEmployees,
    ])
    const shuffledPrizes = shuffle(remainingPrizes)

    prizeRecipients.forEach((employee, index) => {
      if (index < shuffledPrizes.length) {
        next[employee.id] = shuffledPrizes[index]
      }
    })

    assigned.value = next
    drawOrder.value = shuffle(employees).map((employee) => employee.id)
    hasRun.value = true
    return
  }

  const shuffledEmployees = shuffle(employees)
  const shuffledPrizes = shuffle(prizes)

  shuffledEmployees.forEach((employee, index) => {
    if (index < shuffledPrizes.length) {
      next[employee.id] = shuffledPrizes[index]
    }
  })

  assigned.value = next
  drawOrder.value = shuffledEmployees.map((employee) => employee.id)
  hasRun.value = true
}

function exportToExcel() {
  if (!hasRun.value) return

  const rows = orderedEmployees.value.map((employee, index) => {
    const prize = assigned.value[employee.id]

    return {
      'Order No.': index + 1,
      'Employee ID': employee.id,
      'Employee Name': employee.name,
      Department: employee.department,
      'Assigned Prize': prize ? prize.name : 'No prize',
    }
  })

  const worksheet = XLSX.utils.json_to_sheet(rows)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, 'Raffle Results')

  const date = new Date().toISOString().slice(0, 10)
  XLSX.writeFile(workbook, `raffle-prizes-${date}.xlsx`)
}
</script>

<template>
  <main class="raffle">
    <header class="raffle__header">
      <div>
        <h1>Door Prize Generator</h1>
        <p>Randomly assign raffle prizes to employees.</p>
      </div>
      <div class="raffle__actions">
        <button type="button" class="raffle__button" @click="randomize">
          {{ hasRun ? 'Randomize Again' : 'Randomize Prizes' }}
        </button>
        <button
          type="button"
          class="raffle__button raffle__button--secondary"
          :disabled="!hasRun"
          @click="exportToExcel"
        >
          Export to Excel
        </button>
      </div>
    </header>

    <section class="raffle__panel">
      <h2>Employees</h2>
      <table>
        <thead>
          <tr>
            <th>#</th>
            <th>Name</th>
            <th>Department</th>
            <th>Assigned Prize</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(employee, index) in orderedEmployees" :key="employee.id">
            <td>{{ hasRun ? index + 1 : employee.id }}</td>
            <td>{{ employee.name }}</td>
            <td>{{ employee.department }}</td>
            <td>
              <span v-if="assigned[employee.id]" class="badge badge--won">
                {{ assigned[employee.id].name }}
              </span>
              <span v-else class="badge badge--none">
                {{ hasRun ? 'No prize' : '—' }}
              </span>
            </td>
          </tr>
        </tbody>
      </table>
    </section>

    <footer v-if="hasRun" class="raffle__footer">
      Assigned {{ Object.keys(assigned).length }} of {{ prizes.length }}
      {{ itemsPool ? 'items and prizes' : 'prizes' }} across {{ employees.length }} employees.
    </footer>
  </main>
</template>

<style scoped>
.raffle {
  max-width: 900px;
  margin: 0 auto;
  padding: 2.5rem 1.25rem;
}

.raffle__header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 2rem;
}

.raffle__header h1 {
  margin: 0 0 0.25rem;
  font-size: 1.75rem;
  color: var(--color-heading);
}

.raffle__header p {
  margin: 0;
  color: var(--color-text);
  opacity: 0.8;
}

.raffle__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.raffle__button {
  border: 0;
  border-radius: 8px;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  color: #fff;
  background: hsla(160, 100%, 37%, 1);
  cursor: pointer;
  transition:
    transform 0.15s ease,
    filter 0.2s ease;
}

.raffle__button:hover:not(:disabled) {
  filter: brightness(1.08);
}

.raffle__button:active:not(:disabled) {
  transform: scale(0.98);
}

.raffle__button:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.raffle__button--secondary {
  color: hsla(160, 100%, 25%, 1);
  background: hsla(160, 100%, 37%, 0.15);
  border: 1px solid hsla(160, 100%, 37%, 0.5);
}

.raffle__panel {
  border: 1px solid var(--color-border);
  border-radius: 12px;
  overflow: hidden;
  background: #ffffff;
  box-shadow: 0 8px 24px rgba(44, 62, 80, 0.08);
}

.raffle__panel h2 {
  margin: 0;
  padding: 1rem 1.25rem;
  font-size: 1.1rem;
  color: var(--color-heading);
  border-bottom: 1px solid var(--color-border);
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.92rem;
}

th,
td {
  padding: 0.7rem 1rem;
  text-align: left;
  border-bottom: 1px solid var(--color-border);
}

th {
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--color-text);
  opacity: 0.7;
}

tbody tr:last-child td {
  border-bottom: 0;
}

tbody tr:hover {
  background: hsla(160, 100%, 37%, 0.06);
}

.badge {
  display: inline-block;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 600;
}

.badge--won {
  color: hsla(160, 100%, 25%, 1);
  background: hsla(160, 100%, 37%, 0.15);
}

.badge--none {
  color: var(--color-text);
  opacity: 0.6;
}

.raffle__footer {
  margin-top: 1.5rem;
  font-size: 0.9rem;
  color: var(--color-text);
  opacity: 0.8;
}
</style>
