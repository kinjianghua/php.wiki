
<?php
class Person {
	private $name = "姓名";
	private $age　= 20;
	private $gender = "female";

	//構造関数の特徴
	//訪問権限いらない（public ×)
	//コンストラクタの前に"__"をつける
	//名前は固定　＝　construct
	//引数のリストを持つことができる(ex:$nm)
	//使い方：new クラス名(引数リスト)(ex:$p2 = new Person("shi", 108, "woman");)
	function __construct($nm, $ag, $ge){
		$this->name = $nm;
		$this->age  = $ag;
		$this->gender = $ge;
	}


	// public function setname ($nm){
	// 	$this->name = $nm;
	// }

	public function getname (){
		return $this->name;
	}

    // public function setage($age){
    // 	$this->age = $age;
    // }

	public function getage(){
		return $this->age;
	}

	// public function setgender($gender){
	// 	$this->gender = $gender;
	// }

	public function getgender(){
		return $this->gender;

	}

}

?>