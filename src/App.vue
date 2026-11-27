<script setup>
import { ref, computed } from 'vue'

const currentSeason = ref('秋天')
const themeColor = ref('#f9788b')
const isLoggedIn = ref(false)
const username = ref('')
const password = ref('')
const error = ref('')
const formError = ref('')

const categories = ['上衣', '下装', '连衣裙', '外套', '裤子', '配饰']
const seasons = ['春', '夏', '秋', '冬']

const form = ref({
  name: '',
  category: '上衣',
  color: '#f9788b',
  favorite: false,
  seasons: []
})

const clothes = ref([
  {
    id: 1,
    name: "红色连衣裙",
    imageUrl: "/src/assets/img/RedDress.jpg",
    category: "连衣裙",
    color: "#c0392b",
    favorite: true,
    seasons: ["秋"]
  },
  {
    id: 2,
    name: "蓝色牛仔裤",
    imageUrl: "/src/assets/img/BlueJeans.webp",
    category: "裤子",
    color: "#3f6fa8",
    favorite: false,
    seasons: ["春", "秋"]
  },
  {
    id: 3,
    name: "白色衬衫",
    imageUrl: "/src/assets/img/WhiteT-shirt.webp",
    category: "上衣",
    color: "#f2f0ec",
    favorite: false,
    seasons: ["春", "夏"]
  },
  {
    id: 4,
    name: "黑色毛绒裤",
    imageUrl: "/src/assets/img/BlackFuzzyPants.webp",
    category: "裤子",
    color: "#2f2c29",
    favorite: false,
    seasons: ["冬"]
  }
])

const total = computed(() => clothes.value.length)

const favoriteCount = computed(
  () => clothes.value.filter((item) => item.favorite).length
)

function login() {
  if (username.value === 'gmy023' && password.value === '123456') {
    isLoggedIn.value = true
    error.value = ''
    username.value = ''
    password.value = ''
  } else {
    error.value = '账号或密码不正确'
  }
}

function logout() {
  isLoggedIn.value = false
}

function saveItem() {
  if (!form.value.name.trim()) {
    formError.value = '先给这件衣服起个名字吧'
    return
  }
  if (form.value.seasons.length === 0) {
    formError.value = '至少选一个适合的季节'
    return
  }

  formError.value = ''
  clothes.value.unshift({
    id: Date.now(),
    name: form.value.name.trim(),
    imageUrl: '',
    category: form.value.category,
    color: form.value.color,
    favorite: form.value.favorite,
    seasons: [...form.value.seasons]
  })
  resetForm()
}

function resetForm() {
  form.value = {
    name: '',
    category: '上衣',
    color: '#f9788b',
    favorite: false,
    seasons: []
  }
  formError.value = ''
}

function removeItem(id) {
  clothes.value = clothes.value.filter((item) => item.id !== id)
}
</script>

<template>
  <div v-if="!isLoggedIn" class="login">
    <h1>我的 AI 衣橱</h1>
    <p class="sub">登录后查看你的衣橱</p>

    <input v-model="username" placeholder="用户名" />
    <input v-model="password" type="password" placeholder="密码" @keyup.enter="login" />
    <button @click="login">登录</button>

    <p v-if="error" class="error">{{ error }}</p>
    <p class="hint">演示账号 gmy023 / 密码 123456</p>
  </div>

  <div v-else>
    <div class="topbar">
      <h1 :style="{ color: themeColor }">我的 AI 衣橱 {{ currentSeason }}特辑</h1>
      <button class="logout" @click="logout">退出</button>
    </div>

    <p class="stat">{{ total }} 件衣物 · 最爱 {{ favoriteCount }} 件</p>

    <form class="entry" @submit.prevent="saveItem">
      <h2>录入一件衣服</h2>

      <div class="field">
        <label for="item-name">名称</label>
        <input id="item-name" v-model.trim="form.name" type="text" placeholder="如：奶白针织衫" />
      </div>

      <div class="row">
        <div class="field">
          <label for="item-category">分类</label>
          <select id="item-category" v-model="form.category">
            <option v-for="c in categories" :key="c">{{ c }}</option>
          </select>
        </div>

        <div class="field color-field">
          <label for="item-color">颜色</label>
          <input id="item-color" v-model="form.color" type="color" />
        </div>
      </div>

      <div class="field">
        <label>季节</label>
        <div class="chips">
          <label
            v-for="s in seasons"
            :key="s"
            class="chip"
            :class="{ active: form.seasons.includes(s) }"
          >
            <input v-model="form.seasons" type="checkbox" :value="s" />
            {{ s }}
          </label>
        </div>
      </div>

      <label class="check">
        <input v-model="form.favorite" type="checkbox" />
        标记为最爱
      </label>

      <p v-if="formError" class="error form-error">{{ formError }}</p>

      <div class="actions">
        <button type="submit" class="primary">保存</button>
        <button type="button" class="ghost" @click="resetForm">清空</button>
      </div>
    </form>

    <h3>已录入（{{ total }} 件）</h3>

    <ul v-if="clothes.length">
      <li v-for="item in clothes" :key="item.id">
        <img v-if="item.imageUrl" :src="item.imageUrl" :alt="item.name" class="item-pic" />
        <div v-else class="swatch" :style="{ background: item.color }"></div>

        <h2>
          {{ item.name }}
          <span v-if="item.favorite" class="heart">❤</span>
        </h2>
        <p class="meta">{{ item.category }}</p>
        <p class="tags">
          <span v-for="s in item.seasons" :key="s" class="tag">{{ s }}</span>
        </p>

        <button class="remove" @click="removeItem(item.id)">删除</button>
      </li>
    </ul>

    <p v-else class="empty">衣橱还是空的，录入第一件吧</p>
  </div>
</template>
