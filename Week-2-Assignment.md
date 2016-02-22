`import sys`  


`sign = input("Enter Sign: ")`  

`number = input("Enter Number: ")`  

`number2 = input("Enter Second Number: ")`  

`calc = 0;`  


`print(type(number))`  

`print(type(sign))`  

`print(type(number2))`  


`if(sign == '+'):`  

	`calc = int(number) + int(number2)`  


	`print(calc)`  


`elif(sign == '-'):`  

	`calc = int(number) - int(number2)`  


	`print(calc)`  


`elif(sign == '*'):`  

	`calc = int(number) * int(number2)`  



	`print(calc)`  


`elif(sign == '/'):`  

	`calc = int(number) / int(number2)`  


	`print(calc)`  
