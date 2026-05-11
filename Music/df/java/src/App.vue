<script setup>
import { reactive, ref } from 'vue'

const periods = [
  { label: '1', locked: false },
  { label: '2', locked: false },
  { label: 'BREAK', locked: true },
  { label: '3', locked: false },
  { label: '4', locked: false },
  { label: 'LUNCH', locked: true },
  { label: '5', locked: false },
  { label: '6', locked: false },
  { label: 'BREAK', locked: true },
  { label: '7', locked: false },
  { label: '8', locked: false },
]
const days = ['Mo', 'Tu', 'We', 'Th', 'Fr']

const timetable = reactive({
  Mo: ['UI/UX Prac', 'D/F', 'BREAK', 'CG Prac', 'Math II', 'LUNCH', 'IS', 'CL', 'BREAK', 'D/F', 'ITY'],
  Tu: ['D/F', 'CG Prac', 'BREAK', 'CL', 'D/F Prac', 'LUNCH', 'SE', 'CN', 'BREAK', 'D/F', 'IT'],
  We: ['D/F', 'SE', 'BREAK', 'DGP', 'CL', 'LUNCH', 'CG Prac', 'Math II', 'BREAK', 'CN', 'ITY'],
  Th: ['SE', 'CL', 'BREAK', 'CG Prac', 'Math II', 'LUNCH', 'D/F', 'IT', 'BREAK', 'CN', 'ITY'],
  Fr: ['DGP', 'F/B', 'BREAK', 'CG Prac', 'KN', 'LUNCH', 'Math II', 'SE', 'BREAK', 'CL', 'IT'],
})

const activityForm = reactive({
  day: 'Mo',
  periodIndex: 0,
  title: '',
})

const activityMessage = ref('')

function addActivity() {
  const cleanTitle = activityForm.title.trim()
  if (!cleanTitle) {
    activityMessage.value = 'Please enter an activity name.'
    return
  }

  if (periods[activityForm.periodIndex].locked) {
    activityMessage.value = 'Choose a class period, not BREAK or LUNCH.'
    return
  }

  timetable[activityForm.day][activityForm.periodIndex] = cleanTitle
  activityMessage.value = `Activity added for ${activityForm.day}, period ${periods[activityForm.periodIndex].label}.`
  activityForm.title = ''
}
</script>

<template>
  <main class="wrapper">
    <h1>L3SOD B Class Timetable</h1>
    <p class="subtitle">Photo-style weekly schedule (tight match) with activity entry point</p>

    <section class="card">
      <table>
        <thead>
          <tr>
            <th>Day</th>
            <th
              v-for="(period, index) in periods"
              :key="`${period.label}-${index}`"
              :class="{ breakHead: period.locked }"
            >
              {{ period.label }}
            </th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="day in days" :key="day">
            <td class="day">{{ day }}</td>
            <td v-for="(subject, index) in timetable[day]" :key="`${day}-${index}`">
              <span :class="{ block: subject === 'BREAK' || subject === 'LUNCH' }">{{ subject }}</span>
            </td>
          </tr>
        </tbody>
      </table>
    </section>

    <section class="card entry-point">
      <h2>Activity Entry Point</h2>
      <form @submit.prevent="addActivity" class="form-grid">
        <label>
          Day
          <select v-model="activityForm.day">
            <option v-for="day in days" :key="day" :value="day">{{ day }}</option>
          </select>
        </label>

        <label>
          Period
          <select v-model.number="activityForm.periodIndex">
            <option v-for="(period, idx) in periods" :key="`${period.label}-${idx}`" :value="idx">
              {{ period.label }} {{ period.locked ? '(locked)' : '' }}
            </option>
          </select>
        </label>

        <label class="wide">
          Activity / Subject
          <input
            v-model="activityForm.title"
            type="text"
            placeholder="e.g. Revision, Debate, Guest Lecture"
          />
        </label>

        <button type="submit">Add Activity</button>
      </form>
      <p class="feedback">{{ activityMessage }}</p>
    </section>
  </main>
</template>

<style scoped>
.wrapper {
  max-width: 1120px;
  margin: 2rem auto;
  padding: 1rem;
  color: #1f2937;
}

h1 {
  margin-bottom: 0.25rem;
  font-size: 1.9rem;
}

.subtitle {
  margin-top: 0;
  margin-bottom: 1rem;
  color: #4b5563;
}

.card {
  background: #ffffff;
  border: 1px solid #d1d5db;
  border-radius: 10px;
  padding: 1rem;
  margin-bottom: 1rem;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.82rem;
}

th,
td {
  border: 1px solid #e5e7eb;
  padding: 0.45rem;
  text-align: center;
}

th {
  background: #f3f4f6;
  font-size: 0.78rem;
}

.breakHead {
  background: #e5e7eb;
  color: #374151;
}

.day {
  font-weight: 600;
  background: #f9fafb;
  text-align: left;
}

.block {
  display: inline-block;
  padding: 0.1rem 0.35rem;
  border-radius: 4px;
  background: #eef2ff;
  color: #4338ca;
  font-weight: 600;
}

.entry-point h2 {
  margin-top: 0;
}

.form-grid {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  align-items: end;
}

label {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  font-weight: 500;
}

select,
input,
button {
  font: inherit;
  padding: 0.5rem 0.65rem;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
}

button {
  background: #2563eb;
  color: #ffffff;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #1d4ed8;
}

.wide {
  grid-column: span 2;
}

.feedback {
  min-height: 1.2rem;
  margin-top: 0.75rem;
  color: #1d4ed8;
}

@media (max-width: 700px) {
  .wide {
    grid-column: span 1;
  }
}
</style>
