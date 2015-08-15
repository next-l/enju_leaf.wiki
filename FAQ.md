### 資料の形態と貸出区分の関係: CDやDVDを使おうとすると Carrier Type でエラーになる（Enju Leaf 1.1.0.rc12以前）

「資料の形態」のCDの名前をcdに、DVDの名前をdvdに変更すればエラーがなくなり使えるようになります。
Enju Leaf 1.1.0.rc13からはこの現象はおきません。

参考：
![image](https://cloud.githubusercontent.com/assets/1328499/3893718/6da48ca8-223d-11e4-93c7-18a4bb6f6cd2.png)

参考： https://github.com/next-l/enju_leaf/issues/230

### ユーザの権限、参照権限と実際にできることの関係がわかりません

http://localhost:8080/profiles/ 以下で閲覧できる利用者情報ですが、閲覧ができる対象者、編集できる対象者は、それぞれの利用者の権限と参照権限との関係で決まるため、ここで整理します。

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