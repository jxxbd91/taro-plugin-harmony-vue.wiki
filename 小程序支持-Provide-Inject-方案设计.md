## 问题背景

`vue` 组件转换到微信原生组件之后，在嵌套结构中，会丢失 `vue` 内部的上下级关系。这样在使用到 `provide/inject` 的场景中，无法将上层组件的内容传递到下层组件中。是一种能力缺失，针对这种问题 `taro` 并没有提供解决方案。

例如有如下代码：

```
<parent-component props="{{ {size: 20} }}">
  <child-component />
  <child-component />
  <child-component />
</parent-component>

```

如果要在 `child-component` 中获取到 `parent-component` 中的 `props.size`，在 `web` 中可以在 `parent-component` 中通过 `provide` 的方式向下层组件注入数据，并且可以是响应式的。然后在 `child-component` 通过 `inject` 去获取到对应的数据来达到目的。同样的代码片段如果放在微信的 `.wxml` 文件中，下层组件无法获取到注入的数据。

一般 `parent-component` 组件中会有如下代码：

```
// parent-component.jsx
export default defineComponent({
  props: {
    size: {
      type: Number,
    }
  },
  setup() {
    provide("size", props.size);
    return () => <View>
      ...
      // web 中
      {slots.default?.()}
      // 小程序中
      <native-slot></native-slot>
    </View>
  }
});

```

`child-component` 代码如下：

```
// child-component.jsx
export default defineComponent({
  setup() {
    const size = inject("size");
    return () => <View>
      ...
    </View>
  }
});

```

`web` 中可以通过 `provide` 注入数据是因为在同一个 `vue` 运行时中，vue 可以通过 `slot` 管理上下层组件的关联性，上层组件可以通过往下层组件的 `instance.vnode.appContext` 上挂载对应的数据，然后下层组件通过 `inject` 可以在当前组件的 `instance.vnode.appContext` 拿到对应的数据。然而在微信小程序运行环境下，没有办法使用 `vue` 的 `slot`，而是微信小程序自己的 `native-slot`，没有办法建立上下层关系。

## 小程序嵌套组件通信方式

对于这种需要在嵌套层级关系的组件中传递数据，微信小程序有自己的一套做法，通过 `relations` 来描述嵌套层级的关系，进而传递数据。

- [[组件间关系](https://developers.weixin.qq.com/miniprogram/dev/framework/custom-component/relations.html)](https://developers.weixin.qq.com/miniprogram/dev/framework/custom-component/relations.html)

做法如下：

1. 在 `parent-component` 的配置文件中声明 `type` 为 `child` 的下层节点

```
Component({
  created() {
    // 生成一个当前上层组件的 id，并且挂载在小程序组件实例上，后续会通过这个 id 进行嵌套组件的关联
    this.id = `space-id-${Math.random().toFixed(6).substring(2)}`;
  },
  relations: {
    "../child-component/index": {
      type: "child", // 关联的目标节点应为子节点
    },
  }
})

```

1. 在 `child-component` 的配置文件中声明 `type` 为 `parent` 的上层节点

```
Component({
  relations: {
    "../parent-component/index": {
      type: "parent", // 关联的目标节点应为子节点
    },
  }
})

```

1. 通过以上两步建立起了上下层关联关系之后，可以在 `child-component` 中通过 `getRelationNodes` 方法获取到关联节点。

```
// child-component.jsx
export default defineComponent({
  setup(props) {
    // 获取父级节点
    const parent = props._scope.getRelationNodes("../parent-component/index")?.[0];
    return () => <View>
      ...
    </View>
  }
});

```

通过上面三个步骤，就可以在 `child-component` 中获取到上层组件 `parent-component` 小程序组件实例，进而可以获取到上层组件中的数据内容。

## Taro 支持 relations

虽然微信小程序是支持 relations 的，但是遗憾的是 taro 本身并没有实现对 relations 的支持，需要帮助 taro 实现这一能力的支持。

relations 本身并没有特别的逻辑，只是作为一个配置声明存在，需要做的就是让 taro 把 vue3 的组件编译成为微信原生小程序之后可以支持 relaitons，在看以下内容之前推荐先阅读 [[vue3 组件编译成微信小程序组件的结构](https://git.nevint.com/wad/horo/-/issues/10#note_2243179)](https://git.nevint.com/wad/horo/-/issues/10#note_2243179)。

Taro 会把 vue3 组件编译成如下代码

```
{
...
"./src/components/icon/index.tsx": fucntion() {
    ...
    var component = (__webpack_require__("../../common/temp/node_modules/.pnpm/registry.npmmirror.com+@tarojs+taro-loader@3.6.7_vue@3.3.4/node_modules/@tarojs/taro-loader/lib/raw.js!./src/components/icon/index.tsx")["default"])
    var config = {...};
    var inst = Component((0,_tarojs_plugin_framework_vue3_dist_runtime__WEBPACK_IMPORTED_MODULE_3__.createNativeComponentConfig)(component, vue__WEBPACK_IMPORTED_MODULE_4__.h, config))
    }
}

```

主体就是 `Component(createNativeComponentConfig(component, h, config))` 这一段，这一段代码是 `taro build` 时通过`webpack loader` 生成的。

```
// taro-plugin-vue3/src/loader-meta.ts
export function getLoaderMeta (): ILoaderMeta {
  return {
    importFrameworkStatement: `
import { h, createApp } from 'vue'
`,
    mockAppStatement: `
const App = createApp({})
`,
    frameworkArgs: 'h, config',
    creator: 'createVue3App',
    creatorLocation: '@tarojs/plugin-framework-vue3/dist/runtime',
    importFrameworkName: 'h',
    isNeedRawLoader: true,
    extraImportForWeb: '',
    execBeforeCreateWebApp: '',
  }
}

// taro-loader/native-component.ts
export default function (this: webpack.LoaderContext<any>) {
  ...
  // 读取组件目录下的 `index.config.ts` 文件
  const config = getPageConfig(loaderConfig, this.resourcePath)
  const configString = JSON.stringify(config)
  ...

  const prerender = `
if (typeof PRERENDER !== 'undefined') {
  ${globalObject}._prerender = inst
}`

  return `${setReconciler}
import { createNativeComponentConfig } from '${creatorLocation}'
${importFrameworkStatement}
var component = require(${stringify(componentPath)}).default
var config = ${configString};
var inst = Component(createNativeComponentConfig(component, ${frameworkArgs}))
${options.prerender ? prerender : ''}
export default component
`
}

```

上面的代码最终会把组件目录下的 `index.config.ts` 文件读取作为配置，然后传给 `createNativeComponentConfig` 方法，并将其返回值作为最终的组件配置用在 `Component` 调用中。

```
// taro-plugin-vue3/src/runtime/connect-native.ts
export function createNativeComponentConfig (component, h: typeof createElement, componentConfig) {
  const componentObj: Record<string, any> = {
    options: componentConfig,
    properties: {
      props: {...}
    },
    created () {...},
    attached () {...},
    ready () {...},
    detached () {...},
    pageLifetimes: {...},
    methods: {...}
  }

  return componentObj
}

```

小程序运行时代码中，最终会把 `index.config.ts` 中的配置项作为 `Component({options: xxx})` 中的 `options`，并不是属性名称为 `relations` 的属性。这就是 taro 无法支持 `relations` 的原因，需要修改最终的配置项为 `Component({relations: xxx, options: yyy})`。学习 taro 的编译过程，可以同样地使用loader把生成的代码做转换，唯一的要求是这个 loader 的执行时机需要晚于 `taro-loader/native-component.ts` 执行，然后就可以对产物做自定义的转换。

由于 `index.config.ts` 中的配置项会全部作为 `options`，所以需要创建一份新的配置文件，为了更加通用，可以把这份配置放到 `Component()` 配置项的根节点下，最终的代码类似： `Component({...createNativeComponentConfig(component, h, config), ...extendConfig})`。

先看一下 `taro-loader/native-component.ts` 是在什么时机被插入作为 `webpack loader` 执行的。通过分析 taro 的构建源代码可以知道，taro 在将源代码编译成不同平台的产物代码时，是通过注册不同的平台插件来实现的，编译成微信小程序原生组件是通过 `taro-webpack5-runner/src/plugins/BuildNativePlugin.ts` 进行的转换，`taro-loader/native-component.ts` 是在 `apply` 方法中注入，时机是 `compiler.webpack.NormalModule.getCompilationHooks(compilation).loader.tap` 的调用时，源代码可以参考 [[plugins/MiniPlugin](https://github.com/NervJS/taro/blob/next/packages/taro-webpack5-runner/src/plugins/MiniPlugin.ts#L258)](https://github.com/NervJS/taro/blob/next/packages/taro-webpack5-runner/src/plugins/MiniPlugin.ts#L258)。那么只需要确保新增的 `loader` 晚于这个时机即可。最简单的做法就是，在同样的 `webpack plugin` 执行时机，插入一个新的 `loader` 即可，要提供的 `webpack plugin` 非常的简单：

```
// relations-webpack-plugin.js
const path = require("path");

const PLUGIN_NAME = "relations-plugin";

function isLoaderExist(loaders, loaderName) {
  return loaders.some(item => item.loader === loaderName);
}

class RelationsPlugin {
  constructor() {}

  apply(compiler) {
    compiler.hooks.compilation.tap(PLUGIN_NAME, (compilation) => {
compiler.webpack.NormalModule.getCompilationHooks(compilation).loader.tap(PLUGIN_NAME, (_loaderContext, module) => {
          if (module.miniType === "PAGE") {
              const loaderName = path.resolve(__dirname, './taro-loader-relations');
              if (!isLoaderExist(module.loaders, loaderName)) {
                  module.loaders.unshift({
                      loader: loaderName,
                      options: {},
                  });
              }
          }
      });
  });
  }
}

module.exports = RelationsPlugin;

```

然后通过 `RelationsPlugin` 插入 `taro-loader-relations` 即可，`taro-loader-relations` 的实现也非常的简单：

```
const path = require("path");

module.exports = function (resource) {

  const resourcePath = this.resourcePath;
  const basename = path.basename(resourcePath);
  // 提供一份新的配置项
  const configPath = resourcePath.replace(basename, "extend.config.ts");

  let newResource = resource;

  try {
    require.resolve(configPath);
    newResource = `
      import extendConfig from './extend.config.ts';
      ${newResource}
    `;
    // 替换掉 `native-component.ts` 中的代码
    newResource = newResource.replace("Component(createNativeComponentConfig(component, h, config))", "Component({...createNativeComponentConfig(component, h, config), ...extendConfig})");

    return newResource;
  } catch (err) {}

  return resource;
};

```

最后在 `taro` 的配置文件中添加自定义的 `webpack plugin` 就可以了。

```
// config/index.js
const config = {
  ...
  mini: {
    ...
    webpackChain(chain) {
       chain.merge(
         plugin: {
           'relations-plugin': {
             plugin: require('../taro-plugins/relations'),
           }
         }
       )
    }
  }
}

```

经过上面的步骤就可以实现 `taro` 中兼容 `relations` 配置项了。

> 这里最好的实现是给 taro 提交 pr，从源代码上支持这种变更。
> 

## Horo 中的做法

有了上面的解决方案，接下来要做的事情就是把小程序中的这种做法兼容的 Taro 编译之后的微信小程序组件库中，并且可以保持 `web` 中 `provide/inject` 类似的开发体验，做到一码多端，降低跨平台的成本。

微信小程序的 `relations` 可以给嵌套层级的多个组件之间建立联系，有了这种方式，可以很容易就想到可以从上层组件注册一个唯一ID，然后在下层组件中获取到这个唯一ID，然后就可以把上层组件需要 `provide` 的数据挂载到一个全局对象上，用唯一ID作为 `scope_id`，进而在下层组件中通过唯一ID获取到 `scope_id` 对应的数据。我们需要的使用方式大概代码框架如下：

```
// parent-component.jsx
setup() {
  useProvide([
    {
      key: "size",
      value: ref(props.size)
    },
    ...
  ]);
}

// child-component.jsx
setup() {
  const { size } = useInject([
    {
      key: "size",
      default: ref("20px"),
    }
  ]);
}

```

上面的这种方式跟 `vue` 提供的 `provide/inject` 使用方式非常类似，唯一要做的就是把 `provide/inject` 由原来单个注册的方式包装成支持多个，可以很方便地在 `web` 中实现 `useProvide/useInject`。

```
import { provide } from "vue";

const useProvide = (options: {key: string; value: any}) => {
  if (web 场景) {
     options.forEach((option) => {
       provide(option.key, option.value);
     })
   } else {
     ...
   }
}

const useInject = (options: {key: string; default: any}) => {
  if (web 场景) {
     return options.reduce((result, {key, default}) => {
       result[key] = inject(key, efault);
       return result;
     }, {} as any);
   } else {
     ...
   }
}

```

下面要做的是在微信小程序中也支持这种使用方式：

```
// ./store.ts
import { shallowRef } from "vue";

import type { ShallowRef } from "vue";

// 全局的 store 对象，不使用 ref 而是用 shallowRef 是为了避免 store 中嵌套的 ref 属性发生自动解包， https://vuejs.org/api/reactivity-advanced.html#shallowref

const store = shallowRef<any>({}) as ShallowRef<any>;

export { store };

// ./provider.ts
import { provide, getCurrentInstance } from "vue";
import { store } from "./store";

const useProvide = (options: {key: string; value: any}) => {
   if (web 场景) {
     options.forEach((option) => {
       provide(option.key, option.value);
     })
   } else {
     // 获取 当前组件的 props._scope，props._scope 在 taro 编译成小程序之后，表示的当前小程序组件实例本身，也就是 `Component` 配置项中的 `this`
     const scope = (getCurrentInstance()?.props?._scope ?? {}) as any;
     // 数组转换成对象，将传入进来的对象列表合并到一个对象上
     const providerData = options.reduce((res, item) => {
       res[item.name] = item.value;

       return res;
     }, {} as any);
     // 向 store 上挂载数据，scope.id 是小程序组件上手动添加的 `id` 属性，在 `extend.config.js` 中的 `created` 声明周期中添加在 `this` 上的
     if (!(scope.id in store.value)) {
      store.value = {
        ...store.value,
        // 这里使用 shallowRef 的目的同样是为了避免发生自动解包
        [scope.id]: shallowRef(providerData),
      };
    } else {
      store.value[scope.id].value = providerData;
    }
   }
}

const useInject = (options: {key: string; default: any}[]) => {
  if (web 场景) {
     return options.reduce((result, {key, default}) => {
       result[key] = inject(key, efault);
       return result;
     }, {} as any);
   } else {
     // 获取 当前组件的 props._scope，props._scope 在 taro 编译成小程序之后，表示的当前小程序组件实例本身，也就是 `Component` 配置项中的 `this`
     const scope = (getCurrentInstance()?.props?._scope ?? {}) as any;
     // 获取小程序组件实例上挂载的 parentNodePath 属性，parentNodePath 是在 extend.config.js 中声明的 relations 中的上层组件的路径
     const parentNodePath = scope?.parentNodePath;
     // 通过 parentNodePath 获取到对应的上层节点，从而获取到对应的 id
     const parentId = scope.getRelationNodes(parentNodePath)?.[0]?.id;
     // 获取 store 下对应的 parentId 的数据
     const provider = computed(() => {
       return store.value?.[parentId]?.value;
     });
     return options.reduce((result, option) => {
       result[key] = provider.value?.[option.key] ?? option.default;
       return result;
    }, {} as any);
   }
}

```

以上就是完整的 taro 中支持使用跨平台的 `useProvide/useInject` 两个自定义 `composition api` 的过程