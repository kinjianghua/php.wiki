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