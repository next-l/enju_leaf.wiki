## 目次

* [資料の形態と貸出区分の関係](#%E8%B3%87%E6%96%99%E3%81%AE%E5%BD%A2%E6%85%8B%E3%81%A8%E8%B2%B8%E5%87%BA%E5%8C%BA%E5%88%86%E3%81%AE%E9%96%A2%E4%BF%82-cd%E3%82%84dvd%E3%82%92%E4%BD%BF%E3%81%8A%E3%81%86%E3%81%A8%E3%81%99%E3%82%8B%E3%81%A8-carrier-type-%E3%81%A7%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%AB%E3%81%AA%E3%82%8Benju-leaf-110rc12%E4%BB%A5%E5%89%8D)
* [ユーザ情報の閲覧・編集と権限の関係](#%E3%83%A6%E3%83%BC%E3%82%B6%E3%81%AE%E6%A8%A9%E9%99%90%E5%8F%82%E7%85%A7%E6%A8%A9%E9%99%90%E3%81%A8%E5%AE%9F%E9%9A%9B%E3%81%AB%E3%81%A7%E3%81%8D%E3%82%8B%E3%81%93%E3%81%A8%E3%81%AE%E9%96%A2%E4%BF%82%E3%81%8C%E3%82%8F%E3%81%8B%E3%82%8A%E3%81%BE%E3%81%9B%E3%82%93)

## 資料の形態と貸出区分の関係: CDやDVDを使おうとすると Carrier Type でエラーになる（Enju Leaf 1.1.0.rc12以前）

「資料の形態」のCDの名前をcdに、DVDの名前をdvdに変更すればエラーがなくなり使えるようになります。
Enju Leaf 1.1.0.rc13からはこの現象はおきません。

参考：
![image](https://cloud.githubusercontent.com/assets/1328499/3893718/6da48ca8-223d-11e4-93c7-18a4bb6f6cd2.png)

参考： https://github.com/next-l/enju_leaf/issues/230

## ユーザの権限、参照権限と実際にできることの関係がわかりません

リクエスト [/profiles/](http://enju.next-l.jp/profiles/) 以下で管理している利用者情報は、閲覧ができる対象者、編集できる対象者は、対象利用者の権限と参照権限との関係で決まるため、ここで整理します。

【ユーザ情報の閲覧（参照権限）】

<table>
<tr>
<th rowspan="2" colspan="2"></th>
<th colspan="5">閲覧対象者の参照権限 (required_role)</th>
</tr>
<tr>
<th>非ログイン<br/>利用者<br/>(Guest)</th>
<th>一般利用者<br/>(User)</th>
<th>図書館員<br/>(Librarian)</th>
<th>管理者<br/>(Administrator)</th>
</tr>
<tr>
<th rowspan="5">閲<br/>覧<br/>者<br/>の<br/>権<br/>限</th>
<th>非ログイン<br/>利用者<br/>(Guest)</th>
<td>○</td>
<td>×</td>
<td>×</td>
<td>×</td>
</tr>
<tr>
<th>一般利用者 (User)</th>
<td>○</td>
<td>○</td>
<td>×</td>
<td>×</td>
</tr>
<tr>
<th>図書館員 (Librarian)</th>
<td>○</td>
<td>○</td>
<td>○</td>
<td>×</td>
</tr>
<tr>
<th>管理者 (Administrator)</th>
<td>○</td>
<td>○</td>
<td>○</td>
<td>○</td>
</tr>
</table>

【ユーザ情報の編集】

<table>
<tr>
<th rowspan="2" colspan="2"></th>
<th colspan="4">編集対象者の権限 (role)</th>
</tr>
<tr>
<th>一般利用者 (User)</th>
<th>図書館員 (Librarian)</th>
<th>管理者 (Administrator)</th>
</tr>
<tr>
<th rowspan="4">編集者<br/>の権限</th>
<th>一般利用者 (User)</th>
<td>× <sup>注1</sup></td>
<td>×</td>
<td>×</td>
</tr>
<tr>
<th>図書館員 (Librarian)</th>
<td>○</td>
<td>○</td>
<td>×</td>
</tr>
<tr>
<th>管理者 (Administrator)</th>
<td>○</td>
<td>○</td>
<td>○</td>
</tr>
</table>

* ※注1: ただし、ユーザ自身の情報は編集できる。

【ユーザ情報の削除】

<table>
<tr>
<th rowspan="2" colspan="2"></th>
<th colspan="4">削除対象者の権限 (role)</th>
</tr>
<tr>
<th>一般利用者 (User)</th>
<th>図書館員 (Librarian)</th>
<th>管理者 (Administrator)</th>
</tr>
<tr>
<th rowspan="4">削除者<br/>の権限</th>
<th>一般利用者 (User)</th>
<td>×</td>
<td>×</td>
<td>×</td>
</tr>
<tr>
<th>図書館員 (Librarian)</th>
<td>○ <sup>注1</sup></td>
<td>×</td>
<td>×</td>
</tr>
<tr>
<th>管理者 (Administrator)</th>
<td>○ <sup>注1</sup></td>
<td>○ <sup>注2</sup></td>
<td>○ <sup>注3</sup></td>
</tr>
</table>

* ※注1: ただし、貸出中の本がある場合には、削除できない。
* ※注2: 図書館員権限（Librarian）を持つユーザが最後の一人になっている場合には削除できない。
* ※注3: 管理者権限（Administrator）を持つユーザが最後の一人になっている場合には削除できない。