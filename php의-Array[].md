<?php

$arr = [];


$k = "key";

for($i = 0; $i<10; $i++){
	//array_push($arr[$k], $i);
	$arr[$k][] = $i;
}

var_dump($arr);