## **概要**
本システムは、以下の機能を備えたタスク管理システムです。
* 新規登録
* タスク、状態の検索
* 編集
* 削除

## **技術**
* Vueバーション：Vue3
* Node.jsのバーション：24.15.0
* データベースを使わず、ローカルストレージでブラウザ上にデータを保存します。

## **処理詳細**
### **_タスク新規登録_**

> タスクと期限を入力して、登録をする。
<img width="499" height="166" alt="image" src="https://github.com/user-attachments/assets/e8e0ba2a-2973-47c7-8637-7ef862439da8" />

> タスク又は期限を入力しないで登録する場合は、入力チェックを行い、エラーメッセージを表示します。
<img width="499" height="166" alt="image" src="https://github.com/user-attachments/assets/5ea618f9-4764-4e95-9f97-231f69a83925" />

> タスクに記号を入力して登録すると、空文字に置き換えて削除します。（記号入力不可）
<img width="499" height="166" alt="image" src="https://github.com/user-attachments/assets/f07858d4-16e4-4db2-98f7-418c58147c5c" />

> 期限はカレンダーから日付を選べます。
<img width="598" height="396" alt="image" src="https://github.com/user-attachments/assets/93a4bb29-bb9e-47d0-8925-e64172b01374" />

### **_タスク一覧_**
> 登録したタスクが一覧に表示されます。
<img width="1189" height="96" alt="image" src="https://github.com/user-attachments/assets/0b7966f1-3cab-4f40-82f4-319c454dc848" />

> 編集ボタンを押下すると、タスク、期限、状態が編集可能になります。
<img width="1193" height="93" alt="image" src="https://github.com/user-attachments/assets/815a0e6b-0720-42f4-8d95-2671aed7dd0e" />

> 編集時にタスク名又は期限が未入力の場合、バリデーションチェックを行います。
<img width="1184" height="111" alt="image" src="https://github.com/user-attachments/assets/09e7a352-d6ac-4c70-80d4-14acac1fbd11" />

> 期限が本日以前のタスクは、赤字で表示されます。
<img width="1197" height="92" alt="image" src="https://github.com/user-attachments/assets/8bdb5bf3-9bbe-4682-9f51-ae3884c3520b" />

> 状態を完了に編集すると、タスク一覧から非表示になります。

> 削除ボタンを押下すると、一覧から削除されます。

### **_タスク検索_**
> タスク名を入力してEnterキーを押すと対象タスクが一覧に表示されます。
<img width="1215" height="305" alt="image" src="https://github.com/user-attachments/assets/f0e12334-0fa5-4de6-92d4-b8aa56cc772e" />

> チェックボックスは複数選択できます。チェックを入れると、該当するタスクが表示されます。
<img width="1217" height="340" alt="image" src="https://github.com/user-attachments/assets/2ecef2ee-8d04-4128-a1f8-fbe7c9c21cf7" />

> 完了チェックボックスにチェックすると、状態完了のタスクが表示し、編集ボタンが非活性になります。
<img width="1216" height="313" alt="image" src="https://github.com/user-attachments/assets/baf6a894-5d8c-4b36-a345-f8adf88c7521" />










