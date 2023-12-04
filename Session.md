# AP5&AP6で利用するsessionについて

**sessionというデータの入れ物を利用すると、データを一定期間保存する事が出来る。**

　例えば、ログイン時にユーザのIDをsessionで記憶しておいて、他のページで使う　みたいな事が出来る。

## sessionの使い方(sessionに記憶させる)

Sessionを利用するには、まずControllerで記憶させる。
記憶させるには以下のように書く。

![image](https://github.com/wa-shipit/2a_micro_first/assets/67351452/9dda6014-7150-4413-8ef0-82c84d80be61)

## sessionの使い方（sessionから取り出す）

sessionから値を取り出すには以下のように書く。
htmlで取り出して表示する事も出来るし、Controllerで取り出す事も出来る。

### HTMLで取り出して表示させる場合

`th:text=${session.しまったときの名前}`
のように書いて取り出す事が出来る。

↓例↓

![image](https://github.com/wa-shipit/2a_micro_first/assets/67351452/2b358a9e-2513-4af0-8550-094f650b0d10)

画面はこのように表示される。

![image](https://github.com/wa-shipit/2a_micro_first/assets/67351452/5697d28b-c098-4943-acaa-0c739da05c1f)

### Controllerで取り出す場合

`String 変数名 = (String) session.getAttribute("sessionにしまった時の名前");`

のようにして取り出す事が出来る。

↓例↓

![image](https://github.com/wa-shipit/2a_micro_first/assets/67351452/848792b8-7b54-43b9-b1a0-f2fb49398554)


# まとめ

![image](https://github.com/wa-shipit/2a_micro_first/assets/67351452/67c48ea5-0d09-4d8c-b780-6542ab9c5e95)





