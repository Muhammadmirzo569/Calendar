<template>
  <div class="calendar-container">
    <div class="calendar-header">
      <button @click="prevMonth">‹</button>
      <h2>{{ monthName }} {{ currentYear }}</h2>
      <button @click="nextMonth">›</button>
    </div>

    <div class="calendar-weekdays">
      <div v-for="day in weekdays" :key="day" class="weekday">
        {{ day }}
      </div>
    </div>

    <div class="calendar-days">
      <div
        v-for="(day, index) in daysInMonth"
        :key="index"
        class="day"
        :class="{ 'other-month': day.isOtherMonth }"
        @click="openModal(day)"
      >
        {{ day.date.getDate() }}
        <ul v-if="events[formatDate(day.date)]" class="events-list">
          <li v-for="(event, idx) in events[formatDate(day.date)]" :key="idx">
            {{ event }}
            <button class="delete-btn" @click.stop="removeEvent(day.date, idx)">×</button>
          </li>
        </ul>
      </div>
    </div>

    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <h3>Schedule Event</h3>
        <input
          v-model="eventName"
          type="text"
          placeholder="Event Name"
        />
        <p class="selected-date">Date: {{ selectedDate }}</p>

        <button @click="createEvent">Create Event</button>
        <button class="close-btn" @click="closeModal">Cancel</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      currentMonth: new Date().getMonth(),
      currentYear: new Date().getFullYear(),
      weekdays: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
      daysInMonth: [],

      showModal: false,
      selectedDate: "",
      eventName: "",
      events: {}
    };
  },
  computed: {
    monthName() {
      return new Date(this.currentYear, this.currentMonth).toLocaleString("default", {
        month: "long"
      });
    }
  },
  methods: {
    generateCalendar() {
      this.daysInMonth = [];
      const firstDay = new Date(this.currentYear, this.currentMonth, 1);
      const lastDay = new Date(this.currentYear, this.currentMonth + 1, 0);

      let startDay = firstDay.getDay() || 7;
      for (let i = 1; i < startDay; i++) {
        this.daysInMonth.push({
          date: new Date(this.currentYear, this.currentMonth, 1 - (startDay - i)),
          isOtherMonth: true
        });
      }

      for (let d = 1; d <= lastDay.getDate(); d++) {
        this.daysInMonth.push({
          date: new Date(this.currentYear, this.currentMonth, d),
          isOtherMonth: false
        });
      }
    },
    formatDate(date) {
      return date.toISOString().split("T")[0];
    },
    openModal(day) {
      if (!day.isOtherMonth) {
        this.selectedDate = this.formatDate(day.date);
        this.showModal = true;
      }
    },
    closeModal() {
      this.showModal = false;
      this.eventName = "";
    },
    createEvent() {
      if (this.eventName.trim()) {
        if (!this.events[this.selectedDate]) {
          this.events[this.selectedDate] = [];
        }
        this.events[this.selectedDate].push(this.eventName);
        this.closeModal();
      }
    },
    removeEvent(date, index) {
      const key = this.formatDate(date);
      this.events[key].splice(index, 1);
      if (this.events[key].length === 0) {
        delete this.events[key]; // agar eventlar tugasa tozalash
      }
    },
    prevMonth() {
      if (this.currentMonth === 0) {
        this.currentMonth = 11;
        this.currentYear--;
      } else {
        this.currentMonth--;
      }
      this.generateCalendar();
    },
    nextMonth() {
      if (this.currentMonth === 11) {
        this.currentMonth = 0;
        this.currentYear++;
      } else {
        this.currentMonth++;
      }
      this.generateCalendar();
    }
  },
  mounted() {
    this.generateCalendar();
  }
};
</script>

<style>
.calendar-container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f9fafb;
  color: #111827;
  padding: 20px;
  box-sizing: border-box;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 28px;
  font-weight: bold;
  margin-bottom: 20px;
}

.calendar-weekdays,
.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.day {
  min-height: 120px;
  border: 1px solid #e5e7eb;
  background: white;
  border-radius: 8px;
  padding: 5px;
  text-align: left;
  font-size: 16px;
  cursor: pointer;
  position: relative;
  transition: background 0.2s;
}
.day:hover {
  background: #e0f2fe;
}
.other-month {
  color: #9ca3af;
}

.events-list {
  margin-top: 5px;
  font-size: 12px;
  list-style: none;
  padding: 0;
}
.events-list li {
  background: #3b82f6;
  color: white;
  border-radius: 4px;
  padding: 2px 4px;
  margin-top: 2px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.delete-btn {
  background: transparent;
  border: none;
  color: #f87171;
  font-weight: bold;
  margin-left: 6px;
  cursor: pointer;
}
.delete-btn:hover {
  color: #dc2626;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal {
  background: #111827;
  color: white;
  padding: 20px;
  border-radius: 12px;
  width: 400px;
  max-width: 90%;
}
.modal input {
  width: 100%;
  padding: 10px;
  margin: 15px 0;
  border-radius: 6px;
  border: 1px solid #374151;
  background: #1f2937;
  color: white;
}
.selected-date {
  margin-bottom: 10px;
  color: #9ca3af;
}
button {
  margin-top: 10px;
  padding: 10px 14px;
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
button:hover {
  background: #2563eb;
}
.close-btn {
  background: #ef4444;
  margin-left: 10px;
}
.close-btn:hover {
  background: #dc2626;
}
</style>
 