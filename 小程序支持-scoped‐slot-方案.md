## 背景

> Vue scoped-slot
> 

开局一张图

![image](https://github.com/user-attachments/assets/3b4ca6c3-ba7d-4d3e-ba6d-1fe2116c2e9f)

在 vue3 中存在一些应用场景，插入的 slot 有些参数只有在组件被真正实例化的时候才能确定，有点像回调函数，只有在 callback 真正的调用的时候才清楚需要回传哪些参数。看一个真实的业务场景代码：

```
// MyComponent.jsx
setup(props, { slots }) {
  return () => <div>
    <ul>
      {
        props.list.map(item => <li>
          {slots.default?.(item)}
        </li>
      }
    </ul>
  </div>
}

// parent.jsx
setup(){
  return () => <div>
    <MyComponent>
      {
        {
          default: (item) => <div class={item.clazz}>{{item.name}}</div>
        }
      }
    </MyComponent>
  </div>
}

```

在一个循环中调用外部传进来的 `slot` 是一个比较常见的业务场景（例如一些列表展示、`swipe` 等），微信小程序中的 `slot` 可以通过 `<native-slot>` 标签来接收，但是不能在 `slot` 标签上传递参数，无法实现 `scoped-slot` 同样的功能。

## 小程序解决方案

针对以上业务场景，微信小程序有一套自己的解决方案，使用[[抽象节点](https://developers.weixin.qq.com/miniprogram/dev/framework/custom-component/generics.html)](https://developers.weixin.qq.com/miniprogram/dev/framework/custom-component/generics.html)的方式，在组件内部先用一个占位组件声明参数，然后在父级模板中可以传递一个真正的组件去替换掉占位组件（非常类似 `react` 中的 `render component` 的做法）。

例如在微信小程序中有一个 `checkbox-group` 组件，其模板结构如下：

```
// checkbox-group.wxml
<view>
  <view wx:for="{{list}}">
    <checkbox-placeholder value="{{item.value}}" label="{{item.label}}" />
  </view>
</view>

```

然后在 `checkbox-group` 的配置文件中，把 `checkbox` 声明为虚拟节点，而不是实际节点，虚拟节点的名称可以是任意的，只是起到一个占位的作用，只要确保配置文件中的组件名称与模板中使用的名称保持一致即可。

```
{
  "componentGenerics": {
    "checkbox-placeholder": true
  },
  // 不要声明为实际组件节点
"usingComponents":{"checkbox-placeholder":"./checkbox/index"}
}

```

在父级模板中使用 `checkbox-group` 时需要手动传入真正的 `checkbox-placeholder` 组件

```
// parent.wxml
<checkbox-group
  generic:checkbox-placeholder="checkbox"
>
</checkbox-group>

```

`parent` 的配置文件如下：

```
{
  "usingComponents": {
    "checkbox-group": "./checkbox-group/index",
    "checkbox": "./checkbox/index"
  }
}

```

通过以上几个步骤就可以将真实的 `checkbox` 传入到 `checkbox-group` 作为 `slot` 渲染，并且可以传递对应的参数（需要在 `checkbox` 中接收对应的 `props`）。

## Taro 对虚拟节点的支持

虽然微信小程序提供了抽象节点的方式达到 `scoped-slot` 类似的效果，但是 `taro` 中不支持 `componentGenericis` 这个配置项，无法支持抽象节点的使用，所以这里需要做的就是补齐 `taro` 对`componentGenericis`的支持。

可以先看一下在 `taro` 组件中按照微信小程序的方式使用虚拟节点会发生什么。

1. 组件配置文件中添加 `componentGenericis` 配置会发生什么。

```
// checkbox-group/index.config.ts

export default {
  componentGenericis: {
    "checkbox-placeholder": true
  }
}

```

1. 在组件 `render` 函数中使用占位组件

```
setup(props) {
  return () => <View>
    {
      props.list.map(item =>
        <checkbox-placeholder value={item.value} label={item.label} />
      )
    }
  </View>
}

```

将上面源代码经过 `taro` 编译之后运行在微信小程序上，测试之后发现两个问题：

1. 由于没有任何关于 `checkbbox-placehoder` 的依赖说明，`jsx` 无法判断其是不是一个自定义的标签还是一个自定义的组件

![image](https://github.com/user-attachments/assets/7beb88ac-f92b-41f5-af6d-b889ec7461be)

1. 编译出来的小程序产物中，`base.wxml` 文件中也没有生成 `checkbox-placeholder` 的渲染模板

> 关于 taro 生成微信小程序模板的更多介绍可以看 https://taro-docs.jd.com/docs/platform-plugin/template
> 

第一个问题比较简单，这个其实根 `taro` 本身没有关系，`taro` 在编译 `vue jsx` 时，使用的是 `babel-preset-taro` ，在转换 `vue3 jsx` 时使用的是 [`[@vue/babel-plugin-jsx](https://www.npmjs.com/package/@vue/babel-plugin-jsx)`](https://www.npmjs.com/package/@vue/babel-plugin-jsx)，其提供了 `isCustomElement` 可以让开发者指定是否是自定义的元素节点，所以可以通过修改这个配置项来实现：

```
// babel.config.js

const path = require("path");

// babel-preset-taro 更多选项和默认值：
// https://github.com/NervJS/taro/blob/next/packages/babel-preset-taro/README.md

module.exports = api => {
  const isTest = api.env('test');
  // You can use isTest to determine what presets and plugins to use.

  const presets = [
    ['taro', {
      framework: 'vue3',
      ts: true,
      vueJsx: {
        isCustomElement: (tag) => {
          // 指定 checkbox-placeholder 为自定义元素，跳过 jsx 对节点的编译
          return tag.includes('checkbox-placeholder');
        },
      },
    }],
  ];

  const plugins = [
    path.resolve(__dirname, './taro-plugins/babel-emit.js'),
    path.resolve(__dirname, './taro-plugins/babel-icon-svg.js'),
  ];

  if (isTest) {
    // @ts-ignore
    presets.push('@vue/app');
    plugins.push("@babel/proposal-private-methods");
  }
  return {
    presets,
    plugins,
  };
};

```

第二个问题需要解决的是让 `taro` 可以正确读取 `componentGenericis` 配置，并且将配置中的内容作为第三方组件编译成正确的模板。实际上在 `taro` 中是支持混合使用原生小程序组件的，只需要在组件配置中声明对应的 `usingComponents` 配置，然后在 `render` 函数中直接使用就可以。这样就可以通过追踪 `usingComponents` 的编译过程来反向补齐 `taro` 对 `componentGenericis` 能力的支持。

```
// checkbox-group/index.config.ts

export default {
  usingComponents: {
    "checkbox-placeholder": "../../checkbox/index"
  }
}

```

以上配置声明好了 `checkbox-placeholder` 作为原生小程序组件，`taro` 在编译过时会通过分析 `usingComponents` 中的内容来收集第三方组件，然后在生成模板的过程中生成对应的第三方组件的模板

```
// taro-webpack5-runner/src/plugin/MiniPlugin.ts
  /**
   * 读取页面、组件的配置，并递归读取依赖的组件的配置
   */
  compileFile (file: IComponent) {
    const filePath = file.path
    const fileConfigPath = file.isNative ? this.replaceExt(filePath, '.json') : this.getConfigFilePath(filePath)
    // 读取 组件对应的 配置文件 -- checkbox-group/index.config.ts
    const fileConfig = readConfig(fileConfigPath)
    // 获取 usingComponents 对象内容
    const usingComponents = fileConfig.usingComponents

    // 递归收集依赖的第三方组件
    if (usingComponents) {
      const componentNames = Object.keys(usingComponents)
      const depComponents: Array<{ name: string, path: string }> = []
      // config/index.js 中的路径别名
      const alias = this.options.alias
      for (const compName of componentNames) {
        // 组件路径
        let compPath = usingComponents[compName]

        if (isAliasPath(compPath, alias)) {
          compPath = replaceAliasPath(filePath, compPath, alias)
          fileConfig.usingComponents[compName] = compPath
        }

        depComponents.push({
          name: compName,
          path: compPath
        })

        // 收集为第三方组件依赖，存储在 componentConfig.thirdPartyComponents 这个 Map 中，看到这一步就可以了，生成模板的时候会从该 Map 中读取已经收集好的第三方组件，然后生成对应的模板
        if (!componentConfig.thirdPartyComponents.has(compName) && !file.isNative) {
          componentConfig.thirdPartyComponents.set(compName, new Set())
        }
      }
      ...
    }
    ...
  }

  /** 生成小程序相关文件 */
  async generateMiniFiles (compilation: Compilation, compiler: Compiler) {
    const { RawSource } = compiler.webpack.sources
    const { template, modifyBuildAssets, modifyMiniConfigs, isBuildPlugin, sourceDir } = this.options
    const baseTemplateName = this.getIsBuildPluginPath('base', isBuildPlugin)
    const baseCompName = 'comp'
    const customWrapperName = 'custom-wrapper'
    const isUsingCustomWrapper = componentConfig.thirdPartyComponents.has('custom-wrapper')

    ...
    // 生成模板的方法
    // baseTemplateName -> base.wxml
    // template.buildTemplate -> shared/src/template.ts 的 UnRecursiveTemplate.buildTemplate
    // componentConfig -> 上面 compileFile 方法中写入第三方组件的对象 scope
    this.generateTemplateFile(compilation, compiler, baseTemplateName, template.buildTemplate, componentConfig)

    ...
  }

 // shared/src/template.ts
 export class UnRecursiveTemplate extends BaseTemplate {

  public buildTemplate = (componentConfig: ComponentConfig) => {
    this.componentConfig = componentConfig
    if (!this.miniComponents) {
      this.componentsAlias = getComponentsAlias(this.internalComponents)
      this.miniComponents = this.createMiniComponents(this.internalComponents)
    }
    const components = Object.keys(this.miniComponents)
      .filter(c => componentConfig.includes.size && !componentConfig.includeAll ? componentConfig.includes.has(c) : true)

    let template = this.buildBaseTemplate()
    for (let i = 0; i < this.baseLevel; i++) {
      template += this.supportXS
        ? this.buildOptimizeFloor(i, components, this.baseLevel === i + 1)
        : this.buildFloor(i, components, this.baseLevel === i + 1)
    }

    return template
  }

  protected buildFloor (level: number, components: string[], restart = false) {
    if (restart) return this.buildContainerTemplate(level, restart)

    let template = components.reduce((current, nodeName) => {
      const attributes: Attributes = this.miniComponents[nodeName]
      const nodeAlias = this.componentsAlias[nodeName]._num
      return current + this.buildComponentTemplate({ nodeName, nodeAlias, attributes }, level)
    }, '')

    template += this.buildPlainTextTemplate(level)
    // 增加第三方组件模板
    template += this.buildThirdPartyTemplate(level, this.componentConfig)
    template += this.buildContainerTemplate(level, restart)

    return template
  }

  // 实际上是从 BaseTemplate 中继承过来的，便于阅读，放到了这里
  protected buildThirdPartyTemplate (level: number, componentConfig: ComponentConfig) {
    const { Adapter, isSupportRecursive, supportXS, nestElements } = this
    const nextLevel = isSupportRecursive ? 0 : level + 1
    let template = ''

    const data = !isSupportRecursive && supportXS
      ? `${this.dataKeymap('i:item,l:l')}`
      : this.dataKeymap('i:item')

    componentConfig.thirdPartyComponents.forEach((attrs, compName) => {
      if (compName === 'custom-wrapper') {
        template += `
<template name="tmpl_${level}_${compName}">
  <${compName} i="{{i}}" l="{{l}}" id="{{i.uid||i.sid}}" data-sid="{{i.sid}}">
  </${compName}>
</template>
  `
      } else {
        if (!isSupportRecursive && supportXS && nestElements.has(compName) && level + 1 > nestElements.get(compName)!) return

        let child = supportXS
          ? `<template is="{{xs.e(${isSupportRecursive ? 0 : 'cid+1'})}}" data="{{${data}}}" />`
          : `<template is="tmpl_${nextLevel}_${Shortcuts.Container}" data="{{${data}}}" />`

        if (isFunction(this.modifyThirdPartyLoopBody)) {
          child = this.modifyThirdPartyLoopBody(child, compName)
        }

        // 这里就是最终生成的结果，compName 是 checkbox-placeholder
        template += `
<template name="tmpl_${level}_${compName}">
  <${compName} ${this.buildThirdPartyAttr(attrs, this.thirdPartyPatcher[compName] || {})} id="{{i.uid||i.sid}}" data-sid="{{i.sid}}">
    <block ${Adapter.for}="{{i.${Shortcuts.Childnodes}}}" ${Adapter.key}="sid">
      ${child}
    </block>
  </${compName}>
</template>
  `
      }
    })

    return template
  }
}

```

`taro` 经过上面的构建流程，将声明在 `usingComponents` 中配置的组件生成了对应的模板文件。如果按照这个流程，实际上要做的事情还是比较简单的，只需要把 `componentGenerics` 中配置的组件同样添加到 `componentConfig.thirdPartyComponents` 这个 `Map` 中就可以达到目的。从上面的代码解析也可以看出来，接下来真正要做的事情：

- 在 `MiniPlugin.compileFile` 的执行中，加入解析 `componentGenerics` 的过程

在不变更源代码的情况下，可以使用自定义的 `webpack plugin` 替换掉 `MiniPlugin`，先写一个自定义的 `plugin`

```
const path = require("path");

const { default: OriginBuildNativePlugin } = require("@tarojs/webpack5-runner/dist/plugins/BuildNativePlugin");
const { readConfig, isAliasPath, replaceAliasPath, fs } = require("@tarojs/helper/dist/utils");
const { componentConfig } = require("@tarojs/webpack5-runner/dist/utils/component");

// 继承了官方的 plugin
class BuildNativePlugin extends OriginBuildNativePlugin {
  constructor(...props) {
    super(...props);
  }

  // 自定义的 compileFile 方法，由于是新增对 componentGenerics 的解析，对原本的过程没有影响，只需要在前面添加我们自己的逻辑，最后再调用原来的 compileFile 方法即可
  compileFile(file) {
    const filePath = file.path;
    const fileConfigPath = file.isNative ? this.replaceExt(filePath, '.json') : this.getConfigFilePath(filePath);
    const fileConfig = readConfig(fileConfigPath);

    // 获取 componentGenerics 配置内容
    const componentGenerics = fileConfig.componentGenerics;
    if (componentGenerics) {
        const componentNames = Object.keys(componentGenerics);
        const depComponents = [];
        const alias = this.options.alias;
        for (const compName of componentNames) {
            let compPath = componentGenerics[compName];
            if (isAliasPath(compPath, alias)) {
                compPath = replaceAliasPath(filePath, compPath, alias);
                fileConfig.usingComponents[compName] = compPath;
            }
            depComponents.push({
                name: compName,
                path: compPath,
            });

            // 写入 componentConfig.thirdPartyComponents 交给后续流程生成模板文件
            if (!componentConfig.thirdPartyComponents.has(compName) && !file.isNative) {
                componentConfig.thirdPartyComponents.set(compName, new Set());
            }
        }
    }
    // 调用原来的方法以执行后续流程
    super.compileFile(file);
  }
}

module.exports = BuildNativePlugin;

```

有了上面的自定义插件之后，接下来要做的就是把插件集成到 `webpack` 中替换原来的插件

```
// config/index.js

const config = {
  ...
   webpackChain(chain, _webpack) {
      // 由于原来本的 BuildNativePlugin 插件需要外部传入一些配置，所以这里先获取一下 对应的插件配置
      const options = chain.toConfig().plugins.find(plugin => plugin.__pluginConstructorName === "BuildNativePlugin").options;

      // 删除原 BuildNativePlugin 插件
      chain.plugins.delete('miniPlugin');

      chain.merge({
        ...
        plugin: {
          // 添加新的自定义插件
          'BuildNative': {
            plugin: require('../taro-plugins/build-native-plugin'),
            args: [
              // 插件配置
              options,
            ],
          },
        },
      });
    },
}

```

经过以上步骤之后，就可以使用自定义插件提供的 `componentGenerics` 能力了。不过这里还有一个需要注意的地方，由于我们使用虚拟节点的目的是可以在虚拟节点上传递参数，所以生成的模板需要有参数声明，但是目前生成的模板中并没有参数的声明：

```
<template name="tmpl_0_checkbox-placeholder">
  <custom-checkbox-placeholder id="{{i.uid||i.sid}}" data-sid="{{i.sid}}">
    <block wx:for="{{i.cn}}" wx:key="sid">
      <template is="{{xs.e(cid+1)}}" data="{{i:item,l:l}}" />
    </block>
  </custom-tab-content>
</template>

```

可以看到上面模板中的只有 `id` 和 `data-sid` 这两个参数，传入的 `value` 和 `label` 并没有，需要补齐这个能力。理论上来说需要在 `jsx` 中去解析组件调用时传入的参数，然后把解析到的结果传递到模板上，但是这里有一个取巧的办法，上面模板中的变量 `i` 实际上包含了所有的变量，所以这里就可以传一个包含了所有变量的 `props` 即可，最终在组件编写时按需取用就行。最终的模板应该是：

```
<template name="tmpl_0_custom-tab-content">
  <custom-tab-content props="{{i}}" id="{{i.uid||i.sid}}" data-sid="{{i.sid}}">
    <block wx:for="{{i.cn}}" wx:key="sid">
      <template is="{{xs.e(cid+1)}}" data="{{i:item,l:l}}" />
    </block>
  </custom-tab-content>
</template>

```

为了实现上面的结果，需要修改模板的生成。通过分析 `taro` 构建代码发现，`this.generateTemplateFile(compilation, compiler, baseTemplateName, template.buildTemplate, componentConfig)` 方法调用中的 `template.buildTemplate` 实际上是通过 `BuildNativePlugin` 插件的配置传入进去的实例化对象，所以这里可以通过修改插件的配置实现目的。模板生成类的编写比较简单，可以直接通过集成 `taro` 内部提供模板类来实现

```
// custom-template.js
const { UnRecursiveTemplate } = require('@tarojs/shared/dist/template');

class Template extends UnRecursiveTemplate {
  constructor(pluginOptions) {
      super();
      this.supportXS = true;
      this.Adapter = {
          if: 'wx:if',
          else: 'wx:else',
          elseif: 'wx:elif',
          for: 'wx:for',
          forItem: 'wx:for-item',
          forIndex: 'wx:for-index',
          key: 'wx:key',
          xs: 'wxs',
          type: 'weapp',
      };
      this.modifyTemplateResult = (res, nodeName, _level, children) => {
          if (nodeName === 'keyboard-accessory')
              return '';
          if ((nodeName === 'textarea' || nodeName === 'input') && this.pluginOptions.enablekeyboardAccessory) {
              const list = res.split('</template>');
              const componentAlias = this.componentsAlias[nodeName];
              const nodeNameAlias = componentAlias._num;
              const target = `
  <keyboard-accessory style="{{i.cn[0].st}}" class="{{i.cn[0].cl}}" bindtap="eh"  id="{{i.cn[0].uid||i.cn[0].sid}}" data-sid="{{i.cn[0].sid}}">
    <block wx:for="{{i.cn[0].cn}}" wx:key="sid">
      <template is="{{xs.e(cid+1)}}" data="{{i:item,l:l}}" />
    </block>
  </keyboard-accessory>
`;
              const templateFocus = list[1]
                  .replace(children, target)
                  .replace(`_${nodeNameAlias}_focus`, `_${nodeNameAlias}_focus_ka`);
              const templateBlur = list[2]
                  .replace(children, target)
                  .replace(`_${nodeNameAlias}_blur`, `_${nodeNameAlias}_blur_ka`);
              list.splice(3, 0, templateFocus, templateBlur);
              return list.join('</template>');
          }
          return res;
      };
      this.pluginOptions = pluginOptions || {};
  }
  buildXsTemplate() {
      return '<wxs module="xs" src="./utils.wxs" />';
  }
  replacePropName(name, value, componentName, componentAlias) {
      if (value === 'eh') {
          const nameLowerCase = name.toLowerCase();
          if (nameLowerCase === 'bindlongtap' && componentName !== 'canvas')
              return 'bindlongpress';
          return nameLowerCase;
      }
      if (componentName === 'share-element') {
          const mapKeyAlias = componentAlias.mapkey;
          if (value === `i.${mapKeyAlias}`)
              return 'key';
      }
      return name;
  }
  buildXSTepFocus(nn) {
      if (this.pluginOptions.enablekeyboardAccessory) {
          const textarea = this.componentsAlias.textarea._num;
          const input = this.componentsAlias.input._num;
          const ka = this.componentsAlias['keyboard-accessory']._num;
          return `function(i, prefix) {
    var s = i.focus !== undefined ? 'focus' : 'blur'
    var r = prefix + i.${nn} + '_' + s
    if ((i.nn === '${textarea}' || i.nn === '${input}') && i.cn[0] && i.cn[0].nn === '${ka}') {
      r = r + '_ka'
    }
    return r
  }`;
      }
      else {
          return super.buildXSTepFocus(nn);
      }
  }

  buildThirdPartyTemplate (level, componentConfig) {
    const { Adapter, isSupportRecursive, supportXS, nestElements } = this;
    const nextLevel = isSupportRecursive ? 0 : level + 1;
    let template = '';

    const data = !isSupportRecursive && supportXS
      ? `${this.dataKeymap('i:item,l:l')}`
      : this.dataKeymap('i:item');

    componentConfig.thirdPartyComponents.forEach((attrs, compName) => {
      if (compName === 'custom-wrapper') {
        template += `
<template name="tmpl_${level}_${compName}">
  <${compName} i="{{i}}" l="{{l}}" id="{{i.uid||i.sid}}" data-sid="{{i.sid}}">
  </${compName}>
</template>
  `;
      } else {
        if (!isSupportRecursive && supportXS && nestElements.has(compName) && level + 1 > (nestElements.get(compName) ?? 0)) return;

        let child = supportXS
          ? `<template is="{{xs.e(${isSupportRecursive ? 0 : 'cid+1'})}}" data="{{${data}}}" />`
          : `<template is="tmpl_${nextLevel}_${"container"}" data="{{${data}}}" />`;

        if (typeof this.modifyThirdPartyLoopBody === "function") {
          child = this.modifyThirdPartyLoopBody?.(child, compName);
        }

        template += `
<template name="tmpl_${level}_${compName}">
  <${compName} props="{{i}}" ${this.buildThirdPartyAttr(attrs, this.thirdPartyPatcher[compName] || {})} id="{{i.uid||i.sid}}" data-sid="{{i.sid}}">
    <block ${Adapter.for}="{{i.${"cn"}}}" ${Adapter.key}="sid">
      ${child}
    </block>
  </${compName}>
</template>
  `;
      }
    });

    return template;
  }
}

module.exports = Template;

```

有了自定义模板生成类之后，就可以在 `webpack chain` 对插件配置做修改了

```
// config/index.js

const Template = require("../custom-template");

const config = {
  ...
   webpackChain(chain, _webpack) {
      // 由于原来本的 BuildNativePlugin 插件需要外部传入一些配置，所以这里先获取一下 对应的插件配置
      const options = chain.toConfig().plugins.find(plugin => plugin.__pluginConstructorName === "BuildNativePlugin").options;

      options.template = new Template({});
      // 删除原 BuildNativePlugin 插件
      chain.plugins.delete('miniPlugin');

      chain.merge({
        ...
        plugin: {
          // 添加新的自定义插件
          'BuildNative': {
            plugin: require('../taro-plugins/build-native-plugin'),
            args: [
              // 插件配置
              options,
            ],
          },
        },
      });
    },
}

```

最终`scoped-slot` 的跨平台支持的实现基本完成。

```
// checkbox-group/index.config.js
export default {
  componentGenerics: {
    "checkbox-placeholder": true
  }
}

// checkbox-group/index.jsx
setup() {
  ...
  return () => ...
    {
      isWeapp && <checkbox-placeholder value={xxx} label={xxx} />
      isWeb && {
        default: () => slots.default?.({value: xxx, label: xxx})
      }
    }
}

```