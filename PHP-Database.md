<!DOCTYPE html>
<html>
<head>
	<title>lesson11</title>
</head>
<body>
<?php 
//$db = new SQLite3("jin.db");

// $db = mysql_connect('localhost', 'kinjianghua', 'wifi');

// DB接続例：mysqliクラスをオブジェクト化してから使う

$db = new mysqli('localhost', 'kinjianghua', 'wifi', 'saitama');

// ????
if ($db->connect_error) {

    echo $db->connect_error;

    exit();

} else {

    $db->set_charset("utf8");

    echo "接続成功! <br>";

}

// ここにDB処理いろいろ書く（後述）

// 完成済みのSELECT文を実行する

$sql = "SELECT userid, user_name FROM demo";

if ($result = $db->query($sql)) {

    // 連想配列を取得

    while ($row = $result->fetch_assoc()) {

        echo "USER_ID : " . $row["userid"] . ", USER_NAME : " . $row["user_name"] . "<br>";

    }

    // 結果セットを閉じる

    $result->close();
}

// // オブジェクト型

// echo "rows=" . $result->num_rows;

// // 手続き型

// echo "rows=" . mysqli_num_rows($result);

 $db->query("CREATE TABLE product(id INTEGER PRIMARY KEY, name STRING, price INTEGER)");

// $qry = array(
// 	"INSERT INTO produvt (name , price) VALUES('鉛筆' , 80)",
// 	"INSERT INTO produvt (name , price) VALUES('消しゴム' , 50)",
// 	"INSERT INTO produvt (name , price) VALUES('定規' , 200)",
// 	"INSERT INTO produvt (name , price) VALUES('ｺﾝﾊﾟｽ' , 300)",
// 	"INSERT INTO produvt (name , price) VALUES('ボールペン' , 100)");

// foreach($qry as $value){
// 	$value = mb_convert_encoding($value, "UTF-8" , "SJIS");
// 	$db->exec{$value};
// }

// $qry = "SELECT * FROM product";
// $qry = mb_convert_encoding($qry, "UTF-8", "SJIS");
// $data = $db->query($qry);

// DB接続を閉じる
$db->close();

?>
<table border="2">
<tr><th>番号</th><th>商品名</th><th>単価</th></tr>

<?php 
// while($value = $data->fetchArray()){
// 	$id = mb_convert_encoding($value["id"], "SJIS", "UTF-8");
// 	$name = mb_convert_encoding($value["name"], "SJIS","UTF-8");
// 	$price = mb_convert_encoding($value["price"], "SJIS","UTF-8");
// 	print "<tr><td>{$id}</td><td>{$name}</td><td>{$price}</td></tr>";

// }
// $db->close();
?>

</table>
</body>
</html>