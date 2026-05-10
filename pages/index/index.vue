<template>
  <view class="container">
    <!-- 城市输入模块 -->
    <view class="input-section">
      <input 
        v-model="city" 
        placeholder="请输入城市名称（如：北京）" 
        class="city-input"
        @confirm="searchWeather"
      />
      <button @click="searchWeather" class="search-btn">查询</button>
    </view>

    <!-- 天气结果展示模块 -->
    <view class="result-section" v-if="weatherData">
      <view class="city-name">{{ weatherData.city }}</view>
      <view class="weather-info">
        <view class="info-item">
          <text class="label">天气：</text>
          <text class="value">{{ weatherData.weather }}</text>
        </view>
        <view class="info-item">
          <text class="label">温度：</text>
          <text class="value">{{ weatherData.temperature }}</text>
        </view>
        <view class="info-item">
          <text class="label">风力：</text>
          <text class="value">{{ weatherData.wind }}</text>
        </view>
        <view class="info-item" v-if="weatherData.humidity">
          <text class="label">湿度：</text>
          <text class="value">{{ weatherData.humidity }}</text>
        </view>
        <view class="info-item" v-if="weatherData.reportTime">
          <text class="label">更新时间：</text>
          <text class="value">{{ weatherData.reportTime }}</text>
        </view>
      </view>
    </view>

    <!-- 加载状态 -->
    <view v-if="loading" class="loading">查询中...</view>

    <!-- 错误提示 -->
    <view v-if="errorMsg" class="error">{{ errorMsg }}</view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      city: '',
      weatherData: null,
      loading: false,
      errorMsg: ''
    }
  },
  methods: {
    searchWeather() {
      if (!this.city.trim()) {
        this.errorMsg = '请输入城市名称'
        return
      }
      
      this.loading = true
      this.errorMsg = ''
      this.weatherData = null
      
      const url = `https://www.tianqiapi.com/api?version=v9&appid=23035354&appsecret=8YvlPNrz&city=${encodeURIComponent(this.city)}`
      
      uni.request({
        url: url,
        method: 'GET',
        success: (res) => {
          if (res.statusCode === 200 && res.data && res.data.data) {
            const data = res.data.data[0]
            this.weatherData = {
              city: res.data.city,
              weather: data.wea,
              temperature: data.tem,
              wind: `${data.win} ${data.win_speed}`,
              humidity: data.humidity,
              reportTime: res.data.update_time
            }
          } else {
            this.errorMsg = '未找到该城市的天气信息'
          }
        },
        fail: () => {
          this.errorMsg = '网络请求失败，请稍后重试'
        },
        complete: () => {
          this.loading = false
        }
      })
    }
  }
}
</script>

<style>
.container {
  padding: 20px;
}

.input-section {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.city-input {
  flex: 1;
  height: 40px;
  padding: 0 15px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.search-btn {
  padding: 0 20px;
  background-color: #007AFF;
  color: #fff;
  border-radius: 5px;
}

.result-section {
  padding: 20px;
  border: 1px solid #eee;
  border-radius: 10px;
  background-color: #f9f9f9;
}

.city-name {
  font-size: 24px;
  font-weight: bold;
  text-align: center;
  margin-bottom: 20px;
}

.weather-info {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.info-item {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}

.info-item:last-child {
  border-bottom: none;
}

.label {
  color: #666;
}

.value {
  font-weight: bold;
  color: #333;
}

.loading {
  text-align: center;
  padding: 20px;
  color: #666;
}

.error {
  text-align: center;
  padding: 20px;
  color: #FF3B30;
}
</style>
