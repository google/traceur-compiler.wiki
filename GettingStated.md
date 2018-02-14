function foo(){
			bar:{
				try{
					return 42;
				}finally{
					//跳出标签weibar的代码块
					break bar;
				}
			}
			console.log("Crazy");
			return "Hello";
		};
		console.log(foo);
		//Crazy
		//Hello