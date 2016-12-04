	<?php 
	foreach ($product1 as $value1) {
		foreach ($product2 as $value2) {

			print "<tr><td>{$value1}</td><td>";
			print strlen($value1);
			print "</td><td>{$value2}</td><td>";
			print strlen($value2);
			print "</td>";

			if(strcmp($value1, $value2) == 0){
				$mt = "〇";
			} else {
				$mt = "✖";
			}
			print "<td>{$mt}</td></tr>";
		}
	
	 } 
	?>


/* mb_language(string $str) 戻り値　string  内容：マルチバイト言語を設定・取得する（日本語は"ja" または"japanese")
   mb_internal_encoding(string $str) 戻り値　boolean 　内容：文字コードを設定する
　 mb_strlen(string $str) 戻り値　integer 内容：マルチバイト文字列の長さを調べる
　 mb_strtoupper(string $str) 戻り値　stirng 内容：マルチバイト文字列を大文字に変換する
   mb_strtolower(string $str) 戻り値　string 内容：マルチバイト文字列を小文字に変換する
   mb_substr(string $str,integer $pos,integer $len) 戻り値string 内容：マルチバイト文字列のpos位置から長さlen の文字列を取り出す
*/
