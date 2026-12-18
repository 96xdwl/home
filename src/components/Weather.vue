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
</template>

<script setup>
import {
  getAdcode,
  getWeather,
  getLocation,
  getOpenMeteoWeather,
} from "@/api";

// 高德开发者 Key（仅覆盖中国大陆 IP 与中国城市）
const mainKey = import.meta.env.VITE_WEATHER_KEY;

// 天气缓存：避免每次刷新都请求定位接口
const CACHE_KEY = "weather-cache";
const CACHE_TTL = 10 * 60 * 1000; // 10 分钟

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

// 读取缓存
const readCache = () => {
  try {
    const raw = localStorage.getItem(CACHE_KEY);
    if (!raw) return null;
    const { time, data } = JSON.parse(raw);
    if (!time || !data?.adCode?.city || !data?.weather?.weather) return null;
    return Date.now() - time < CACHE_TTL ? data : null;
  } catch (error) {
    return null;
  }
};

// 写入缓存（无痕模式等场景写入失败直接忽略）
const writeCache = () => {
  try {
    localStorage.setItem(
      CACHE_KEY,
      JSON.stringify({
        time: Date.now(),
        data: {
          adCode: { ...weatherData.adCode },
          weather: { ...weatherData.weather },
        },
      }),
    );
  } catch (error) {
    // 忽略
  }
};

// WMO 天气代码 → 中文（open-meteo 使用 WMO 4677 编码）
// https://open-meteo.com/en/docs
const codeToText = (code) => {
  const c = Number(code);
  if (c === 0) return "晴";
  if (c === 1) return "晴间多云";
  if (c === 2) return "多云";
  if (c === 3) return "阴";
  if (c === 45 || c === 48) return "雾";
  if (c >= 51 && c <= 57) return "毛毛雨";
  if (c === 61 || c === 63) return "小雨";
  if (c === 65) return "大雨";
  if (c === 66 || c === 67) return "冻雨";
  if (c >= 71 && c <= 75) return "雪";
  if (c === 77) return "米雪";
  if (c >= 80 && c <= 82) return "阵雨";
  if (c === 85 || c === 86) return "阵雪";
  if (c === 95) return "雷阵雨";
  if (c === 96 || c === 99) return "雷阵雨伴冰雹";
  return "未知";
};

// 风向角度 → 中文方位
const degToDir = (deg) => {
  const dirs = ["北", "东北", "东", "东南", "南", "西南", "西", "西北"];
  const index = Math.round((Number(deg) || 0) / 45) % 8;
  return dirs[index] + "风";
};

// 风速（km/h）→ 风力等级（蒲福风级上限表）
const windSpeedToPower = (speed) => {
  const limits = [1, 6, 12, 20, 29, 39, 50, 62, 75, 89, 103, 118];
  const value = Number(speed) || 0;
  const index = limits.findIndex((limit) => value < limit);
  return index === -1 ? 12 : index;
};

// 通道一：高德（中国大陆访问快，数据为国内气象台）
const getAmapWeather = async () => {
  if (!mainKey) return false;
  const adCode = await getAdcode(mainKey);
  // 境外 IP 时 province / city / adcode 均为空数组，此处会直接返回 false
  if (adCode?.infocode !== "10000" || !adCode?.adcode) return false;
  const result = await getWeather(mainKey, adCode.adcode);
  const live = result?.lives?.[0];
  if (!live) return false;
  weatherData.adCode = { city: adCode.city, adcode: adCode.adcode };
  weatherData.weather = {
    weather: live.weather,
    temperature: live.temperature,
    winddirection: live.winddirection,
    windpower: live.windpower,
  };
  return true;
};

// 通道二：open-meteo + ipwho.is（全球覆盖，免 Key，境外自动生效）
const getOpenMeteoData = async () => {
  const loc = await getLocation();
  const result = await getOpenMeteoWeather(loc.latitude, loc.longitude);
  const current = result?.current;
  if (!current) throw new Error("open-meteo 未返回数据");
  weatherData.adCode = {
    city: loc.city || loc.region || "当前位置",
    adcode: null,
  };
  weatherData.weather = {
    weather: codeToText(current.weather_code),
    temperature: Math.round(current.temperature_2m),
    winddirection: degToDir(current.wind_direction_10m),
    windpower: windSpeedToPower(current.wind_speed_10m),
  };
  return true;
};

// 获取天气数据：优先缓存，国内走高德，境外或高德无数据时回落 open-meteo
const getWeatherData = async () => {
  const cached = readCache();
  if (cached) {
    weatherData.adCode = cached.adCode;
    weatherData.weather = cached.weather;
    return;
  }

  try {
    if (await getAmapWeather()) {
      writeCache();
      return;
    }
  } catch (error) {
    console.warn("高德天气不可用，尝试 open-meteo：" + error);
  }

  try {
    if (await getOpenMeteoData()) {
      writeCache();
    }
  } catch (error) {
    // 静默失败：不弹提示，也不展示错误文案
    console.warn("天气信息获取失败：" + error);
  }
};

onMounted(() => {
  // 调用获取天气
  getWeatherData();
});
</script>
