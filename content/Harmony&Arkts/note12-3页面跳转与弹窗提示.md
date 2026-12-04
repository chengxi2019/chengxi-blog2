---
title: note12-3页面跳转与弹窗提示
created: 2026-12-4T:19:23:34
---


``` ts
import { promptAction, router } from "@kit.ArkUI"
@Entry
@Component
struct PromptPage {
  build() {
    Column(){
      Button("跳转>>").fontSize(30).width('60%').onClick(()=>{
        promptAction.showDialog({
          title:"支付警告",
          message:"尚未完成支付，是否离开?",
          buttons:[{text:"取消",color:'#ff0000'},{text:"确定",color:'##ff0000'}]
        }).then((result:promptAction.ShowDialogSuccessResponse)=>{
          if(result.index===1){
            console.log("hzy：执行离开操作");
            router.pushUrl({url:"pages/Index"})
          }else{
            console.log("hzy:点击了取消操作");
          }
        }).catch((err:Error)=>{
          console.log("弹出错误"+err);
        })
      })
    }
    .height('100%')
    .width('100%')
  }
}
```


``` ts
import { router } from "@kit.ArkUI";

@Entry
@Component
struct AlertPage {
  build() {
    Column(){
      Button().fontSize(30).width('65%').onClick(()=>{
        AlertDialog.show({
          title:"删除确认",
          message:"你确定删除该联系人吗",
          alignment:DialogAlignment.Bottom,
          primaryButton:{
            value:"确定",
            action:()=>{
              console.log("hzy:执行删除联系人操作");
              router.pushUrl({url:'pages/Index'})
            }
          },
          secondaryButton:{
            value:"取消",
            action:()=>{console.log("执行取消操作")}
          }
        })
      })
    }
    .height('100%')
    .width('100%')
  }
}
```


``` ts
@Entry
@Component
struct TxtPage {
  @State fruitIndex:number=1;
  @State favFruit:string='';
  private fruits:string[]=['苹果','橘子','香蕉','猕猴桃','西瓜'];
  build() {
    Column(){
      TextInput({text:this.favFruit,placeholder:"选择水果"}).fontSize(22).placeholderFont({size:22})
        .onClick(()=>{TextPickerDialog.show({
          range:this.fruits,
          selected:this.fruitIndex,
          onAccept:(value:TextPickerResult)=>{
            this.fruitIndex=parseInt(value.index.toString())
            this.favFruit=this.fruits[this.fruitIndex]
            console.log("hzy","最爱的水果已更新");
          },
          onCancel:()=>{console.log("hzy","取消水果更新")}
        })

      })
    }
    .height('100%')
    .width('100%')
  }
}
```


``` ts
@Entry
@Component
struct DataPage {
  @State selectData:Date = new Date('2026-12-05')
  build() {
    Column(){
      TextInput({text:this.selectData.toDateString(),placeholder:"选择日期"})
        .fontSize(22).placeholderFont({size:22}).onClick(()=>{
          DatePickerDialog.show({
            start:new Date('1900-1-1'),
            end:new Date('2099-12-31'),
            selected:this.selectData,
            lunar:false,
            showTime:false,
            onDateAccept:(value:Date)=>{
              this.selectData=value;
            },
            onCancel:()=>{console.log("Cancel")}
          })
      })
    }
    .height('100%')
    .width('100%')
  }
}
```