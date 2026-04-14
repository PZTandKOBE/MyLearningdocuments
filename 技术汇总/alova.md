# Alova 网络请求库使用方法

## Alova 实例

与 axios 实例类似，使用 `createAlova` 创建 alova 实例，代码如下

```ts
// src/api/index.ts
import { createAlova } from 'alova'
import GlobalFetch from 'alova/GlobalFetch'
import vueHook from 'alova/vue'

export const ACCESS_TOKEN = 'Bearer ' + 'your_access_token'
export const testURL = 'http://localhost:8080'
export const testAlova = createAlova({
  baseURL: testURL,
  // 响应数据钩子，vue项目就用 alova 提供的 vueHook （必须）
  statesHook: vueHook,
  // 请求适配器，alova 官方推荐使用原生 fetch API 作为请求适配器 （必须）
  requestAdapter: GlobalFetch(),
  // 请求前钩子，可以在这里配置一些通用请求头例如 token，content type等等，相当于 axios 的请求拦截器
  beforeRequest(method) {
    method.config.headers = {
      'content-type': 'application/json',
      Authorization: ACCESS_TOKEN
    }
  },
  // 响应钩子，相当于 axios 的响应拦截器，因为用的是 fetch api 作为请求适配器，因此我们这里把响应数据转化为json格式返回出去
  responded: (response) => response.json()
})
```

## 请求方法 method

所有的请求方法都放在 `src/api/method/` 目录下，例如站点管理的请求接口就放在 `src/api/method/website.ts`

使用 alova 实例发送请求

```ts
// 使用axios发送 get 请求
axiosInstance.get(`/path?query1=value1&query2=value2`, {
  // axios config
})

// 使用 alova 发送get请求
alova.GET<ResponseType>(`/path?query1=value1&query2=value2`, {
  // alova config
  shareRequest: false
  // 与 axios 不同的地方在于，使用alova发送get请求alova会将请求结果缓存 5 分钟，即发送get请求后，后续五分钟发送相同的get请求会直接从缓存中拿数据而不是发送 http 请求，我们可以在 alova config 选项中将 shareRequest 设置为false 关闭这个功能
})

// 此外 alova 对于 typescript 的类型有着更好的支持，上述例子中我们标记了 get 方法返回的数据类型为ResponseType，后续在处理响应数据的时候，response.data 就会提示是 ResponseType 类型的

// 使用 axios 发送 post 请求
axiosInstance.post(
  '/path',
  {
    // request data
  },
  {
    // axios config
  }
)

// 使用 alova 发送 post 请求与 axios 差不多

alova.POST<ResponseType>(
  '/path',
  {
    // request data
  },
  {
    // alova config
  }
)
```

## 对响应数据的类型进行封装

后端返回的 http 响应格式如下：

```ts
{
  code: 200,
  data: {
    // response data
  },
  message: "response message"
}
```

`code,data,message` 这三个字段是固定的，code 的类型为 number，message 的类型为 string，data 根据请求不同，里面的数据类型不同，因此我们可以封装一个基本的响应数据类型，如下：

```ts
// src/types/response-data-model.d.ts
interface AlovaResponse<T> {
  code: number
  data: T
  message: string
}
```

根据请求的接口不同，给泛型 T 传入不同的类型参数，从而获得相应的类型提示

例如添加站点接口 `addWebsite`，该接口的 http 响应数据类型一定是 AlovaRespose 类型，但是该接口为 post 方法，data 字段不返回数据为 null，因此我们可以这样标注数据：

```ts
// src/api/method/website.ts
export const addWebsite = (newWebsiteForm: NewWebsiteForm) => {
  const { belongs, ...rest } = newWebsiteForm
  return testAlova.Post<AlovaResponse<null>>('/auth/website', {
    departmentId: belongs.pop(),
    ...rest
  })
}

// get 方法同理：
export const getWebsiteList = (id: string) => {
  // 该接口返回的数据类型为 WebsiteBaseInfo 类型的数组
  return testAlova.Get<AlovaResponse<WebsiteBaseInfo[]>>(`/auth/website/list?id=${id}`, {
    shareRequest: false
  })
}
```

请求方法封装规则：

1. 所有请求所用到的复杂数据类型需要封装 typescript 类型接口的，全部放在 `src/types/request-data-model.d.ts` 中
2. 所有请求的响应数据的类型接口定义放在 `src/types/response-data-model.d.ts` 中
3. 参考 `src/api/method` 目录中的文件封装接口的方法，将请求所需的参数通过函数传入，函数返回 alova 请求方法实例

## useRequest

在 vue 组件中，使用 useRequest 函数来发送请求，useRequest 表示一次网络请求的发送

与 axios 对比：

使用 axios 发送 get 请求

```ts
// 假设使用 axios 实例封装的请求方法实例放在 /src/api/method/axiosMethod.ts 目录下

// /src/api/method/axiosMethod.ts
export const getList = (query: string) => {
  return axiosInstance.get(`/path?query=${query}`)
}

// ----------------------------------------------------------------
// 需要用到 getList 这个接口的vue组件
import { getList } from 'src/api/method/axiosMethod'

const list = ref<ListItemType[]>()

onMounted(() => {
  getList('query')
    .then((res) => {
      list.value = res.data.data
    })
    .catch((err) => {
      console.error(err)
    })
})
```

使用 alova + useRequest 发送 get 请求

```ts
// src/api/method/website.ts
import { AlovaResponse, WebsiteBaseInfo } from '../../types/response-data-model'
export const getWebsiteList = (id: string) => {
  return testAlova.Get<AlovaResponse<WebsiteBaseInfo[]>>(`/auth/website/list?id=${id}`)
}

// ------------------------------------------------
// src/views/website/WebsiteList.vue

import { ref } from 'vue'
import { getWebsiteList } from '../../api/methods/website'
import { useRequest } from 'alova'
import { WebsiteBaseInfo } from '../../types/response-data-model'

const websiteList = ref<WebsiteBaseInfo[]>([])

// useRequest 函数接收两个参数：methodHandler（必须）,config (可选)
// methodHandler: alova 请求方法实例，即 /src/api/method/website.ts 中导出的 getWebsiteList 方法或者是一个返回 alova 请求方法实例的函数
/**
 * useRequest 函数会返回一个对象，对象包含如下内容：
 * onSuccess :请求成功时的钩子
 * onError： 请求失败或出错时的钩子
 * data： 请求的响应数据
 * loading： 布尔类型，表示请求中还是请求完成
 * send：发送请求的函数
 */
/**
 * 注意：在默认情况下，useRequest 定义的网络请求是会立刻发送的
 * 例如在这里我们使用 useRequest 发送一个getWebsiteList 的请求，在组件加载后会立刻发送这个请求，如果不需要请求自动发送，而是要手动发送，在 config 对象中加上 immediate:false
 * 由于 getWebsiteList 是获取页面初始数据的请求，因此我们让它自动发送，像提交表单之类的操作我们要在用户点击提交按钮之后才发送请求，因此需要关闭自动发送
 * 使用es6 语法解构出 useRequest的onSuccess 和 send 方法
 * 在onSuccess 方法中，处理响应数据，给ref赋值（相当于axios.get().then((res) => {})中的 .then 处理响应数据）
 * send 方法用于在需要更新数据的地方调用send方法重新发送一次 getWebsiteList 请求获取新的数据
 */
const { onSuccess, send: updateList } = useRequest(getWebsiteList('202110098171'), {
  // force：不使用缓存，强制发送请求
  force: (shouldForce) => shouldForce
  // 取消自动发送请求
  // immediate: false
})
onSuccess((response) => {
  // response.data.data 的类型会提示为 WebsiteBaseInfo[]
  websiteList.value = response.data.data
})
```
