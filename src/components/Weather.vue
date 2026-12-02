<template>
  <div class="weather" v-if="weatherData.adCode.city && weatherData.weather.weather">
    <span>{{ weatherData.adCode.city }}&nbsp;</span>
    <span>{{ weatherData.weather.weather }}&nbsp;</span>
    <span>{{ weatherData.weather.temperature }}℃</span>
    <span class="sm-hidden">
      &nbsp;{{
        weatherData.weather.winddirection?.endsWith("风")
          ? weatherData.weather.winddirection
          : weatherData.weather.winddirection + "风"
      }}&nbsp;
    </span>
    <span class="sm-hidden">{{ weatherData.weather.windpower }}&nbsp;级</span>
  </div>
  <div class="weather" v-else>
    <span>天气数据获取失败</span>
  </div>
</template>

<script setup>
import { getAdcode, getWeather, getOtherWeather } from "@/api";
import { Error } from "@icon-park/vue-next";

// 高德开发者 Key
const mainKey = import.meta.env.VITE_WEATHER_KEY;

// 天气数据
const weatherData = reactive({
  adCode: {
    city: null, // 城市
    adcode: null, // 城市编码
  },
  weather: {
    weather: null, // 天气现象
    temperature: null, // 实时气温
    winddirection: null, // 风向描述
    windpower: null, // 风力级别
  },
});

// 取出天气平均值
const getTemperature = (min, max) => {
  try {
    const average = (Number(min) + Number(max)) / 2;
    return Math.round(average);
  } catch (error) {
    console.error("计算温度出现错误：", error);
    return "NaN";
  }
};

// 带重试的请求
const fetchWithRetry = async (fn, retries = 3, delay = 1000) => {
  let lastError;
  for (let i = 0; i < retries; i++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      console.warn(`请求失败，重试 ${i + 1}/${retries}:`, error.message || error);
      if (i < retries - 1) {
        await new Promise((r) => setTimeout(r, delay));
      }
    }
  }
  throw lastError;
};

// 获取天气数据
const getWeatherData = async () => {
  try {
    if (!mainKey) {
      console.log("未配置 Key，使用备用天气接口");
      const result = await fetchWithRetry(() => getOtherWeather());
      const current = result.current_condition?.[0];
      const area = result.nearest_area?.[0]?.areaName?.[0]?.value || "未知地区";
      weatherData.adCode = {
        city: area,
      };
      weatherData.weather = {
        weather: current?.weatherDesc?.[0]?.value || "未知",
        temperature: current?.temp_C || "0",
        winddirection: current?.winddir16Point || "",
        windpower: current?.windspeedKmph ? current.windspeedKmph + " km/h" : "0",
      };
      return;
    } else {
      // 获取 Adcode
      const adCode = await fetchWithRetry(() => getAdcode(mainKey));
      console.log("IP 定位结果:", adCode);
      if (adCode.infocode !== "10000") {
        throw `地区查询失败: ${adCode.info}`;
      }
      weatherData.adCode = {
        city: adCode.city || "未知地区",
        adcode: adCode.adcode,
      };
      // 如果 adcode 为空或空数组（IP 定位返回空数组时），降级到备用接口
      if (!adCode.adcode || (Array.isArray(adCode.adcode) && adCode.adcode.length === 0)) {
        console.log("adcode 为空，降级到备用天气接口");
        const result = await fetchWithRetry(() => getOtherWeather());
        const current = result.current_condition?.[0];
        const area = result.nearest_area?.[0]?.areaName?.[0]?.value || "未知地区";
        weatherData.adCode = {
          city: area,
        };
        weatherData.weather = {
          weather: current?.weatherDesc?.[0]?.value || "未知",
          temperature: current?.temp_C || "0",
          winddirection: current?.winddir16Point || "",
          windpower: current?.windspeedKmph ? current.windspeedKmph + " km/h" : "0",
        };
        return;
      }
      // 获取天气信息
      const result = await fetchWithRetry(() => getWeather(mainKey, weatherData.adCode.adcode));
      console.log("天气接口结果:", result);
      if (!result || !result.lives || result.lives.length === 0) {
        throw "天气数据为空";
      }
      const live = result.lives[0];
      weatherData.weather = {
        weather: live.weather || "未知",
        temperature: live.temperature || "0",
        winddirection: live.winddirection || "",
        windpower: live.windpower || "0",
      };
    }
  } catch (error) {
    console.error("天气信息获取失败:", error);
    onError(`天气信息获取失败: ${error}`);
  }
};

// 报错信息
const onError = (message) => {
  ElMessage({
    message,
    icon: h(Error, {
      theme: "filled",
      fill: "#efefef",
    }),
  });
  console.error(message);
};

onMounted(() => {
  // 调用获取天气
  getWeatherData();
});
</script>