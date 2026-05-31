# authorization-app-practice

## 概要

COACHTECH 教材 Tutorial 10-3「認可機能 ハンズオン演習」で作成した成果物です。
ポリシーを使って、投稿者だけが編集、削除できるようにようにした。

## 使用技術

- PHP 8.x
- Laravel 10.x
- Policy / Gate（認可）
- Laravel Fortify（認証）

## 学んだこと

- PostPolicyの作り方。
- PostPolicyでのupdate/deleteメソッドの書き方。
- コントローラーの$this->authorize()の追加。
- bladeで@canディレクティブを使って表示を制御する方法。

## 動作確認

1.http://localhost にアクセス
2.usera@example.com / password でログイン

3.ユーザーAの投稿にのみ「編集」「削除」ボタンが表示されることを確認

4.ユーザーBの投稿（ID: 3 or 4）を直接編集しようとする（http://localhost/posts/3/edit）

5.403エラーが表示されることを確認

6.ログアウトして userb@example.com / password でログイン

7.同様にユーザーBの投稿にのみボタンが表示されることを確認
