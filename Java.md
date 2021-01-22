# 변수

* 값을 저장하는 공간.
* int num;
* num이라는 변수를 선언.
* num = 5;
> System.out.println(num); ------> 5
* num = 10;
> System.out.println(num); ------> 10
* num의 값은 변할 수 있음.

# 자료형
* int
> 정수형
* char
> 문자형
* double
> 소수형
* String
> 문자형

# 입력문

* JDK에서 제공하는 **Scanner**클래스를 _import문_ 을 이용해 상속하여 사용
* import java.util.Scanner;
> import해서 Scanner클래스 사용
* Scanner scanner = new Scanner(System.in);
> Scanner 클래스의 새로운 인스턴스 생성
* int number = scanner.nextInt();
> 정수형 변수를 입력받아 변수 number에 대입    _**scanner의 nextInt()메서드 사용**_
import java.util.Scanner; // import해서 Scanner클래스 사용

 import java.util.Scanner; // import해서 Scanner클래스 사용

public class FourFive {  
  	public static void main(String[] args) {  
	  	System.out.println("구구단 중 출력할 단은? : ");  
	  	Scanner scanner = new Scanner(System.in);  //JDK애서 제공하는 Scanner클래스  
		int number = scanner.nextInt();            //number는 사용자가 입혁한 값을 받는 변수   
		System.out.println("number : " + number);
# 반복문
* while문
1. System.out.println("*** 6단 ***");  
		int i = 1;  
		while(i < 10) {  
			int result = 6*i;  
			System.out.println(result);  
			i++;
* for문
1. System.out.println("*** 7단 ***");  
		for(int j = 1; j < 10; j++) {  
			System.out.println(7*j); 
# 배열Array
* 크기가 같은 여러개의 데이터를 저장할 수 있는 자료구조.
* 내가 원하는 만큼의 크기가 같은 서랍이 만들어진다.
* 서랍의 번호는 '0'부터 시작한다.
* int[ ] num = new int[10]
# 메서드Method
* 헷갈린다.
* 함수랑 비슷하다. **'어떠한 값을 입력받고 처리를 하고 출력한다'**
* 변환값이 있으면 자료형을 쓴다.
* 변환값이 없음면 void를 쓴다.
* 자료형이나 void 다음은 메서드의 이름을 쓴다. ex) add, showINfo, print
* 이름 다음 ( ) 안에는 입력할 값의 형태를 적는다.
* { } 안에는 process의 과정을 적는다.
* 변환값이 있으면 **return**예약어를 사용.
* 메서드를 사용하려면...






