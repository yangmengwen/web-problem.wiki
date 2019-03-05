Welcome to the web-problem wiki!

> Vue中父子组件传值问题：点击页面上的按钮弹框，弹框封装为一个组件，弹框内容为获取的用户信息，但是一直赋不上值，或者能在子组件中打印出这个对象，但是视图不会更新，尝试在子组件中监听这个对象的值，但是视图有时有值，有时没有值，在子组件中获取不到父组件异步加载的数据
1. 在父组件中获取异步加载数据使用v-if判断当前值是否加载完成，这里使用v-if会在有值的时候才去渲染子组件
2. 在使用对象监听的时候需要注意的是：如果未在data中声明的对象的属性，在实例生成之后新增的对象属性是不会触发视图的变化的
```
<parent>
   <child v-if="propsData" :propsData="propsData"></child>
</parent>
<script>
   export default {
       data(){
           propsData:null//定义一个对象
       }，
       methods: {
           getPropsData(){
              let that = this
              api.getData({params},function(success,data,err){
                  that.propsData = {
                    //在这里赋值
                  }
              })
           }
       }
   }
</script>
```
> 在iOS手机上打开h5页面，长按图片无法调出保存图片的功能：长按总是出现复制文字的框
1.在css中设置{user-select:none;-webkit-user-select:none}
> 在iOS手机上input无法获取焦点：
1. 在css中设置{user-select:text;-webkit-user-select:text}
> 在iOS手机上input失去焦点后页面点击事件失效，吊起键盘输入后页面fixed或absolute定位的元素位置发生变化导致事件失效
1.给input添加onblur事件
```
<input @blur="reverPos"></input>
methods(){
    revertPos() {
         window.scrollTo(0,document.body.scrollTop)
    }
}
```
2.保持页面元素在可视范围内,解决方法参考文章[如何做一个”听话“的input](https://mp.weixin.qq.com/s/sqELdioXlhnAJ-sHrqEuPw)


