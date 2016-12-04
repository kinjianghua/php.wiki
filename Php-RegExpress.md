<?php

foreach ($p1 as $valueptr) {

	foreach ($p2 as $valuestr) {

	print "<tr><td>{$valueptr}</td><td>{$valuestr}</td>";

	$mt = preg_match("/" . $valueptr . "/" , $valuestr)? "〇": "✖";

	print "<td>{$mt}</td></tr>";

        }
    }
?>