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
<img width="513" height="202" alt="image" src="https://github.com/user-attachments/assets/2e040daa-0723-4a09-a9a2-089583a259f4" />

> タスクに記号を入力して登録すると、空文字に置き換えて削除します。（記号入力不可）
<img width="499" height="166" alt="image" src="https://github.com/user-attachments/assets/f07858d4-16e4-4db2-98f7-418c58147c5c" />

> 期限はカレンダーから日付を選べます。
<img width="507" height="397" alt="image" src="https://github.com/user-attachments/assets/6273465a-7585-4635-a185-2987c8e60aff" />

> 既に登録済みのタスク名と同じ名称で登録を試みた場合、重複チェック処理を行います。
<img width="1030" height="364" alt="image" src="https://github.com/user-attachments/assets/7af5841d-2463-4bea-945a-9d88629fc80c" />

### **_タスク一覧_**
> 登録したタスクが一覧に表示されます。
<img width="1012" height="84" alt="image" src="https://github.com/user-attachments/assets/11b6b4cf-198b-471b-9f6f-265155bc1719" />

> 編集ボタンを押下すると、タスク、期限、状態が編集可能になります。
<img width="1008" height="83" alt="image" src="https://github.com/user-attachments/assets/bd2bc506-b483-4325-9f09-ca9fb65cfe5e" />

> 編集時にタスク名又は期限が未入力の場合、バリデーションチェックを行います。
<img width="1034" height="118" alt="image" src="https://github.com/user-attachments/assets/71984c1c-190f-4a21-8815-8d9da1b2ab26" />

> 既に存在しているタスク名を同じ名称を編集した場合、重複チェックを行います。
<img width="1030" height="150" alt="image" src="https://github.com/user-attachments/assets/05fc0fb3-d850-492e-88be-60a079de07c6" />

> 期限が本日以前のタスクは、赤字で表示されます。
<img width="1011" height="86" alt="image" src="https://github.com/user-attachments/assets/72fb27bf-2077-4556-bea4-9a60b845d34e" />

> 状態を完了に編集すると、タスク一覧から非表示になります。

> 削除ボタン押下時、削除の確認ダイアログを表示する。「はい」ボタン押下により、該当タスクが一覧から削除される。
<img width="292" height="105" alt="image" src="https://github.com/user-attachments/assets/eadcb138-341a-47b6-926c-49124f178517" />

> タスクを削除した場合、該当データは一覧から削除されるが、IDの振り直しは行わない。
> > 削除前
<img width="1031" height="164" alt="image" src="https://github.com/user-attachments/assets/6028bd90-b0b5-48d1-8037-1f77108cbfc5" />

> > 削除後
<img width="1015" height="124" alt="image" src="https://github.com/user-attachments/assets/193565f0-929e-4055-b63e-c2839a85d589" />

> ID、タスク、期限の列に昇順🔼降順🔽を分かるように表示されています。クリックすることで一覧のソート順を変更できます。
<img width="1011" height="86" alt="image" src="https://github.com/user-attachments/assets/d31d72a1-b47d-4999-8fed-77b7dc6c4712" />

> > ID_昇順🔼
<img width="1012" height="161" alt="image" src="https://github.com/user-attachments/assets/41718398-8016-4dfa-abdd-08ed820fbe54" />

> > ID_降順🔽
<img width="1011" height="159" alt="image" src="https://github.com/user-attachments/assets/c24b18b4-ac0d-4ee4-8ff3-618189d39af3" />

> > タスク_昇順🔼
<img width="1010" height="159" alt="image" src="https://github.com/user-attachments/assets/48a348f6-d2dc-43f5-9267-57128595e720" />

> > タスク_降順🔽
<img width="1012" height="158" alt="image" src="https://github.com/user-attachments/assets/0a3772df-1d97-4786-8583-76d307a8d320" />

> > 期限_昇順🔼
<img width="1011" height="155" alt="image" src="https://github.com/user-attachments/assets/56d0327d-590c-4cd3-8bc5-01ee70178d2d" />

> > 期限_降順🔽
<img width="1011" height="159" alt="image" src="https://github.com/user-attachments/assets/04bd9870-b8ee-4dbf-8d86-376ede945d8b" />

### **_タスク検索_**
> タスク名を入力してEnterキーを押すと対象タスクが一覧に表示されます。
<img width="1032" height="296" alt="image" src="https://github.com/user-attachments/assets/b8131c3e-ffb1-480f-8935-69b1e4940a8c" />

> チェックボックスは複数選択できます。チェックを入れると、該当するタスクが表示されます。
<img width="1039" height="337" alt="image" src="https://github.com/user-attachments/assets/edde7031-5c03-4749-80fc-da049e8e2961" />

> 完了チェックボックスにチェックすると、状態完了のタスクが表示し、編集ボタンが非活性になります。
<img width="1030" height="297" alt="image" src="https://github.com/user-attachments/assets/c48b8b31-998a-4c24-acd6-11c4c1e33ee2" />
