<template>
  <div class="goal-item">
    <div class="goal_header">
      <h3 v-if="!isEditing" @dblclick="editTitle">{{ goal.title }}</h3>
      <input v-else class="edit-input" :value="goal.title" @blur="saveTitle" @keyup.enter="saveTitle" />
      <span class="goalType">{{ goal.type }}</span>
      <button class="delete-btn" v-on:click="handleDelete">X</button>
    </div>

    <div v-if="goal.type == 'boolean'" class="boolean-control">
      <button
        :class="{ active: goal.current == 1 }"
        v-on:click="toggleBoolean()"
      >
        {{ goal.current == 1 ? 'Completed' : 'Not Done' }}
      </button>
    </div>

    <div v-else class="progress-control">
      <ProgressBar :a="goal.current" :b="goal.max" />
      <div class="controls">
        <button v-on:click="decrease()">-</button>
        <input type="number" v-model="inputVal" @change="setVal" />
        <button v-on:click="increase()">+</button>
      </div>
    </div>

    <small>Created: {{ goal.created }}</small>
  </div>
</template>

<script>
import ProgressBar from './progress-bar.vue'

export default {
  name: 'GoalItem',
  components: { ProgressBar },
  props: {
    goal: Object
  },
  data() {
    return {
      inputVal: this.goal.current,
      isEditing: false
    }
  },
  methods: {
    increase() {
      var val = this.goal.current
      val = val + 1
      if (val > this.goal.max) {
        val = this.goal.max
      }
      this.$emit('update', { id: this.goal.id, current: val })
      this.inputVal = val
      this.$parent.saveToLocalStorage()
    },

    decrease() {
      var val = this.goal.current
      val = val - 1
      if (val < 0) {
        val = 0
      }
      this.$emit('update', { id: this.goal.id, current: val })
      this.inputVal = val
      this.$parent.saveToLocalStorage()
    },

    setVal() {
      var v = parseInt(this.inputVal)
      if (isNaN(v)) v = 0
      if (v < 0) v = 0
      if (v > this.goal.max) v = this.goal.max
      this.$emit('update', { id: this.goal.id, current: v })
    },

    toggleBoolean() {
      var newVal
      if (this.goal.current == 0) {
        newVal = 1
      } else {
        newVal = 0
      }
      this.$emit('update', { id: this.goal.id, current: newVal })
    },

    handleDelete() {
      this.$emit('delete', this.goal.id)
    },

    editTitle() {
      this.isEditing = true
      this.$nextTick(() => {
        document.querySelector('.edit-input').focus()
      })
    },

    saveTitle(e) {
      this.goal.title = e.target.value
      this.isEditing = false
    }
  },
  watch: {
    goal: function(newVal, oldVal) {
      this.inputVal = newVal.current
    }
  },
  mounted() {
    var component = this
    window.addEventListener('keydown', function(e) {
      if (e.key === 'Escape' && component.isEditing) {
        component.isEditing = false
      }
    })
  }
}
</script>

<style scoped>
.goal-item {
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
}

.goal_header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}

.goal_header h3 {
  margin: 0;
  flex: 1;
}

.goalType {
  font-size: 12px;
  padding: 2px 8px;
  background: #e0e0e0;
  border-radius: 4px;
}

.delete-btn {
  background: #ff4444;
  color: white;
  border: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  cursor: pointer;
}

.controls {
  display: flex;
  gap: 5px;
  margin-top: 10px;
  align-items: center;
}

.controls button {
  width: 30px;
  height: 30px;
  font-size: 18px;
  cursor: pointer;
}

.controls input {
  width: 60px;
  text-align: center;
  padding: 5px;
}

.boolean-control button {
  padding: 10px 20px;
  cursor: pointer;
  border: 2px solid #ddd;
  background: white;
  border-radius: 4px;
}

.boolean-control button.active {
  background: #42b883;
  color: white;
  border-color: #42b883;
}

small {
  color: #888;
  display: block;
  margin-top: 10px;
}
</style>
