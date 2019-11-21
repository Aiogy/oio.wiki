<?php
function array_random($arr, $num = 1) {
shuffle($arr);

$r = array();
for ($i = 0; $i <num; $i++) {
$r[] = $arr[$i];
}
return $num == 1 ? $r[0] : $r;
}

$a = array(

"\"i love pussy T.T\" - SpaceBabeTay July 13, 2019",

);
print_r(array_random($a));
?>