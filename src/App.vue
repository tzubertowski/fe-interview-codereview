<template>
  <div class="app">
    <h1>Progress Maker</h1>

    <div class="add-goal">
      <input v-model="Title" placeholder="Goal title" ref="titleInput" />
      <select v-model="type">
        <option value="incremental">Incremental</option>
        <option value="percentage">Percentage</option>
        <option value="boolean">Yes/No</option>
      </select>
      <button v-on:click="AddGoal()">Add Goal</button>
    </div>

    <div class="goals-list">
      <goal-item
        v-for="(item, index) in goals"
        :key="index"
        :goal="item"
        @update="updateGoal"
        @delete="DeleteGoal"
      />
    </div>

    <div class="stats">
      <p>Total goals: {{ totalGoals }}</p>
      <p>Completed: {{ getCompletedCount() }}</p>
      <p>Average progress: {{ calculateAverageProgress() }}%</p>
    </div>

    <div v-if="goals.length > 0" class="danger-zone">
      <button @click="clearAll" style="background: red; color: white;">Clear All</button>
    </div>
  </div>
</template>

<script>
import GoalItem from './components/goalItem.vue'
import moment from 'moment'

export default {
  name: 'App',
  components: {
    GoalItem
  },
  data: function() {
    return {
      goals: [],
      Title: '',
      type: 'incremental',
      nextId: 1,
      timer: null
    }
  },
  computed: {
    totalGoals() {
      var count = 0;
      for (var i = 0; i < this.goals.length; i++) {
        count = count + 1;
      }
      return count;
    }
  },
  methods: {
    AddGoal() {
      var t = this.Title;
      var tp = this.type;

      if (t == '' || t == null) {
        alert('Please enter a title')
        return
      }

      var newGoal = {
        id: this.nextId,
        title: t,
        type: tp,
        current: 0,
        max: 100,
        created: moment().format('YYYY-MM-DD')
      }

      this.goals.push(newGoal)
      this.nextId = this.nextId + 1
      this.Title = ''

      this.$forceUpdate()
    },

    updateGoal(data) {
      for (var i = 0; i < this.goals.length; i++) {
        if (this.goals[i].id == data.id) {
          this.goals[i].current = data.current
        }
      }
    },

    DeleteGoal(id) {
      var newList = []
      for (var x = 0; x < this.goals.length; x++) {
        if (this.goals[x].id != id) {
          newList.push(this.goals[x])
        }
      }
      this.goals = newList
    },

    getCompletedCount() {
      var c = 0
      for (var j = 0; j < this.goals.length; j++) {
        var g = this.goals[j]
        if (g.type == 'boolean') {
          if (g.current == 1) {
            c = c + 1
          }
        } else {
          if (g.current >= g.max) {
            c = c + 1
          }
        }
      }
      return c
    },

    calculateAverageProgress() {
      if (this.goals.length == 0) return 0
      var total = 0
      for (var i = 0; i < this.goals.length; i++) {
        var g = this.goals[i]
        if (g.type == 'boolean') {
          total += g.current * 100
        } else {
          total += (g.current / g.max) * 100
        }
      }
      return Math.round(total / this.goals.length)
    },

    clearAll() {
      this.goals = []
    },

    saveToLocalStorage() {
      localStorage.setItem('goals', JSON.stringify(this.goals))
    }
  },
  mounted: function() {
    console.log('App mounted at: ' + new Date())

    var self = this
    this.timer = setInterval(function() {
      self.saveToLocalStorage()
    }, 5000)

    var saved = localStorage.getItem('goals')
    if (saved != null) {
      this.goals = JSON.parse(saved)
      for (var i = 0; i < this.goals.length; i++) {
        if (this.goals[i].id >= this.nextId) {
          this.nextId = this.goals[i].id + 1
        }
      }
    }

    this.$refs.titleInput.focus()
  },
  created() {
    window.addEventListener('beforeunload', this.saveToLocalStorage)
  }
}
</script>

<style>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial;
}
.add-goal {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.add-goal input {
  flex: 1;
  padding: 8px;
}
.add-goal select {
  padding: 8px;
}
.add-goal button {
  padding: 8px 16px;
  background: #42b883;
  color: white;
  border: none;
  cursor: pointer;
}
.goals-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.stats {
  margin-top: 20px;
  padding: 10px;
  background: #f5f5f5;
  border-radius: 4px;
}
</style>
