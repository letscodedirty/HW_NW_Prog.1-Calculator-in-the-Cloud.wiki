개요:
HW1는 자바 소켓 API를 이용해 계산기 서버와 클라이언트를 구현하는 것을 목적으로 합니다. 특히 서버는 스레드 풀을 사용하여 여러 클라이언트의 4칙 연산 요청을 동시에 처리할 수 있도록 구현함을 요구합니다. 또한, 클라이언트와 서버 간의 통신을 위해 직접 애플리케이션 계층 프로토콜을 정의하여 적용해야 합니다.

간단한 설명:
이 프로그램은 서버 본체(CalculatorServer), 사용자(CalculatorClient), 사용자 클래스 도우미(ConfigLoader)라는 세 가지 클래스로 명확하게 역할을 분리하여 코드를 관리하기 쉽게 구성했습니다. 
CalculatorServer는 ServerSocket을 9999 포트로 열고 listener.accept()를 통해 클라이언트의 접속을 기다리는 서버의 메인 본체입니다. 과제 요구사항인 다중 접속 처리를 위해, ThreadPool을 생성하고 클라이언트가 접속할 때마다 Runnable(CalculatorTask)을 별도의 스레드에 할당하여 계산을 전담시킵니다. 
CalculatorClient는 사용자가 실행하는 프로그램으로, 가장 먼저 new ConfigLoader("server_info.dat")를 호출하여 서버의 주소를 알아냅니다. 
ConfigLoader는 FileReader를 이용해 server_info.dat 텍스트 파일에서 IP와 포트 번호를 읽어오는 유틸리티 역할을 하며, 파일이 없을 때를 대비한 기본값(localhost, 9999)도 가지고 있습니다. 
클라이언트는 ConfigLoader로부터 받은 주소로 new Socket()을 실행해 서버에 연결합니다. 이후 Scanner로 사용자 입력을 받아 PrintWriter로 서버에 전송하고, parseResponse 메소드로 서버가 보낸 프로토콜 응답을 해석하여 화면에 출력합니다.

PROTOCOL:
통신은 크게 클라이언트의 요청(Request)과 서버의 응답(Response)으로 구성됩니다.
먼저, 클라이언트의 요청은 두 가지 형태로 정의됩니다. 첫 번째 형태는 계산 요청으로, [연산자] [정수1] [정수2]와 같이 항상 공백으로 구분된 3개의 토큰 형식을 가집니다. 두 번째 형태는 연결 종료 요청으로, bye라는 단일 문자열을 전송합니다.
다음으로, 서버의 응답은 모든 결과를 [결과 코드] [결과 값(선택사항)] 형식의 단일 문자열로 통일했습니다. [결과 코드]는 2자리 숫자 코드로 정의되며, [결과 값]은 계산이 성공했을 때만 응답에 포함됩니다.

서버 응답 상태 코드는 총 4가지로 정의됩니다. 
첫째, 10은 '계산 성공'을 의미하며, 10 30과 같이 상태 코드와 계산 결과(Value)를 함께 반환합니다. 
(계산 성공) 예시
•  Client 전송: SUB 100 5
•  Server 응답: 10 95
•  서버 처리: 토큰 개수 3개(정상), op1=100, op2=5, COMMAND="SUB"가 확인됩니다. switch 문에서 case "SUB"가 실행되어 100 - 5의 결과인 95를 10 코드와 함께 반환합니다.

둘째, 20은 0으로 나누기 오류를 의미하며, 이는 DIV 25 0과 같은 요청에 대해 20이라는 코드만 반환하는 것으로 처리됩니다. 
(0으로 나누기 오류) 예시
•  Client 전송: DIV 25 0
•  Server 응답: 20
•  서버 처리: 토큰 개수 3개(정상), op1=25, op2=0, COMMAND="DIV"가 확인됩니다. case "DIV"로 진입한 후, if (op2 == 0) 조건이 true가 되므로 실제 계산을 시도하지 않고 20 코드를 반환합니다.

셋째, 30은 인자 오류를 의미합니다. 이 코드는 MIN 5 2 1처럼 토큰의 개수가 3개가 아니거나(if (st.countTokens() != 3)), ADD ten 20처럼 인자를 숫자로 변환할 수 없는(NumberFormatException) 두 가지 주요 예외 상황을 모두 포괄하여 처리합니다. 
토큰 개수 오류
•	Client 전송: MIN 5 2 1
•	Server 응답: 30
•	서버 처리: StringTokenizer가 문자열을 4개의 토큰으로 분리합니다. if (st.countTokens() != 3) 조건이 true가 되므로, 30 코드를 즉시 반환합니다.
숫자 변환 오류
•	Client 전송: ADD ten 20
•	Server 응답: 30
•	서버 처리: 토큰 개수 3개(정상)로 if 문을 통과합니다. try 블록 안에서 Integer.parseInt("ten")을 시도하다가 NumberFormatException이 발생합니다. catch 블록이 이 예외를 잡아 30 코드를 반환합니다.

넷째, 40은 알 수 없는 연산자 오류를 의미합니다. MIN 5 2처럼 토큰 개수는 3개로 맞지만, 연산자가 ADD, SUB, MUL, DIV가 아닌 default 케이스(그 외)에 해당할 때 40을 반환합니다.
(알 수 없는 연산자) 예시
•	Client 전송: MOD 10 3
•	Server 응답: 40
•	서버 처리: 토큰 개수 3개(정상), op1=10, op2=3, COMMAND="MOD"가 확인됩니다. switch 문에서 ADD, SUB, MUL, DIV 어느 케이스와도 일치하지 않아 default 블록이 실행되고 40 코드를 반환합니다.

SOURCE CODES - Server:

import java.io.*;
import java.net.*;
import java.util.StringTokenizer;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
/**
* 계산기 서버의 메인 클래스.
* 스레드 풀을 사용하여 동시에 여러 클라이언트의 접속을 받아
* 계산 요청을 처리하는 기능을 함.
*/
public class CalculatorServer {
// 서버 프로그램의 시작점
public static void main(String[] args) throws Exception {
// 서버 소켓(ServerSocket)을 9999 포트로 열음. 
// try-with-resources 구문을 사용해 프로그램 종료 시 자동으로 소켓을 닫음.
try (ServerSocket listener = new ServerSocket(9999)) {
System.out.println("계산기 서버가 9999 포트에서 실행을 시작합니다...");
// 동시에 20개의 클라이언트를 처리할 수 있는 스레드 풀을 생성.
// (과제 요구사항: 다중 클라이언트 처리)
ExecutorService pool = Executors.newFixedThreadPool(20);
// 서버를 종료하지 않고 계속 실행하기 위한 무한 루프.
while (true) {
// 클라이언트의 접속 요청이 올 때까지 여기서 실행이 멈추고 대기.
// 접속 요청이 오면, 서버는 클라이언트와 통신할 '소켓'을 반환.
Socket socket = listener.accept();
// 새로 생성된 소켓을 'CalculatorTask'라는 작업(Runnable)에 넘겨줌.
// 스레드 풀의 남는 스레드가 이 작업을 맡아서 실행.
// 메인 스레드는 다시 while 루프로 돌아가 다음 접속을 기다림.
pool.execute(new CalculatorTask(socket));
}
}
}
/**
* 각 클라이언트의 실제 계산 처리를 담당하는 작업 클래스.
* Runnable 인터페이스를 구현하여 스레드 풀에서 실행될 수 있음.
*/
private static class CalculatorTask implements Runnable {
private Socket socket; // 클라이언트와 통신할 소켓
// 생성자. 통신할 소켓을 받아 멤버 변수에 저장.
CalculatorTask(Socket socket) {
this.socket = socket;
}
// 스레드가 실제로 실행하는 메인 로직임.
@Override
public void run() {
System.out.println("클라이언트가 연결되었습니다: " + socket);
try (
// 클라이언트로부터 데이터를 읽기 위한 '입력 스트림'을 생성.
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
// 클라이언트에게 데이터를 보내기 위한 '출력 스트림'을 생성.
// true 옵션은 println 호출 시 자동으로 flush(데이터 즉시 전송)하게 함.
PrintWriter out = new PrintWriter(socket.getOutputStream(), true)
) {
String line;
// 클라이언트로부터 한 줄의 메시지가 올 때까지 대기.
// 클라이언트가 "bye"를 보내거나 접속을 끊으면(null) 루프가 종료됨.
while ((line = in.readLine()) != null) {
// 클라이언트가 "bye"를 입력하면 루프를 탈출함.
if ("bye".equalsIgnoreCase(line)) {
break;
}
System.out.println("수신: " + line);
// 핵심 로직. 클라이언트가 보낸 문자열을 calculate 메소드로 넘겨 계산함.
String result = calculate(line);
// 계산 결과를 클라이언트에게 다시 보냄 (송신).
out.println(result);
System.out.println("송신: " + result);
}
} catch (IOException e) {
System.out.println("클라이언트 처리 중 오류 발생: " + socket + " " + e.getMessage());
} finally {
try {
// 통신이 끝나면(루프 탈출 or 오류) 반드시 소켓을 닫아 자원을 해제함.
socket.close();
} catch (IOException e) {
// 소켓 닫기 실패 시 처리 (보통은 무시)
}
System.out.println("클라이언트 연결이 종료되었습니다: " + socket);
}
}
/**
* 문자열로 된 수식을 받아 계산하고, 결과를 프로토콜 문자열로 반환함.
* (과제 요구사항: 4칙 연산 및 예외 처리)
*/
private String calculate(String expression) {
// 클라이언트와 약속한 프로토콜(통신 규칙) 정의
// 성공: "10 [결과값]"
// 오류 (0으로 나눔): "20"
// 오류 (인자/형식): "30"
// 오류 (연산자): "40"
// "ADD 10 20" 같은 문자열을 공백 기준으로 3조각(ADD, 10, 20)으로 나누기.
StringTokenizer st = new StringTokenizer(expression, " ");
// 조각이 3개가 아니면 "인자 개수 오류"로 판단.
// (과제 예시: too many arguments)
if (st.countTokens() != 3) {
return "30"; 
}
try {
// 문자열 조각을 각각 명령어와 숫자로 분리함.
String command = st.nextToken().toUpperCase(); // ADD, SUB...
int op1 = Integer.parseInt(st.nextToken()); // 10
int op2 = Integer.parseInt(st.nextToken()); // 20
// 첫 번째 조각(명령어)에 따라 4칙 연산을 수행.
switch (command) {
case "ADD":
return "10 " + (op1 + op2);
case "SUB":
return "10 " + (op1 - op2);
case "MUL":
return "10 " + (op1 * op2);
case "DIV":
// 나눗셈(DIV)의 경우, 0으로 나누는지 추가로 확인.
// (과제 예시: divided by zero)
if (op2 == 0) {
return "20"; 
}
return "10 " + (op1 / op2);
default:
// ADD, SUB, MUL, DIV가 아닌 "MIN" 같은 명령어가 오면 "알 수 없는 연산자"로 처리.
// (과제 예시: MIN 5 2 1 -> too many arguments, 혹은 알 수 없는 연산자)
// 여기서는 3조각이지만 연산자가 틀린 경우.
return "40"; 
}
} catch (NumberFormatException e) {
// "ADD ten 20"처럼 숫자가 아닌 문자가 오면 이 예외가 발생.
// "인자 형식 오류"로 판단.
return "30"; 
}
}
}
}

SOURCE CODES - Client:

import java.io.*;
import java.net.*;
import java.util.Scanner;
import java.util.StringTokenizer;
/**
* 계산기 클라이언트의 메인 클래스.
* 사용자로부터 키보드 입력을 받아 서버로 전송하고,
* 서버의 응답을 받아 해석한 뒤 화면에 출력.
*/
public class CalculatorClient {
// 클라이언트 프로그램의 시작점
public static void main(String[] args) {
// 1. ConfigLoader 클래스를 이용해 'server_info.dat' 파일에서 서버 정보를 읽어옴.
ConfigLoader config = new ConfigLoader("server_info.dat");
// 2. 읽어온 IP와 포트로 서버에 접속(Socket 생성)을 시도함.
// try-with-resources를 사용해 소켓, 스트림, 스캐너를 자동으로 닫음.
try (
Socket socket = new Socket(config.getServerIp(), config.getPort());
// 서버로부터 데이터를 읽기 위한 '입력 스트림'
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
// 서버로 데이터를 보내기 위한 '출력 스트림' (autoFlush=true)
PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
// 사용자로부터 키보드 입력을 받기 위한 '스캐너'
Scanner scanner = new Scanner(System.in)
) {
System.out.println("서버에 연결되었습니다. (" + config.getServerIp() + ":" + config.getPort() + ")");
// 사용자가 'bye'를 입력할 때까지 계속 실행됨
while (true) {
System.out.print("계산식 (예: ADD 10 20) 또는 'bye' 입력 >> ");
// 사용자로부터 키보드 입력을 한 줄 받음
String outputMessage = scanner.nextLine(); 
// 3. 사용자가 입력한 문자열을 서버로 전송함.
// (PrintWriter의 autoFlush=true로 설정했기 때문에 즉시 전송됨)
out.println(outputMessage);
// 'bye'를 입력했으면 서버에도 보냈으니, 루프를 탈출해서 프로그램을 종료함.
if (outputMessage.equalsIgnoreCase("bye")) {
System.out.println("서버와의 연결을 종료합니다.");
break;
}
// 4. 서버로부터 계산 결과(응답)가 올 때까지 여기서 대기함.
String inputMessage = in.readLine();
// 5. 서버가 보낸 응답(예: "10 30")을 해석해서 화면에 출력함.
parseResponse(inputMessage);
}
} catch (UnknownHostException e) {
// IP 주소(호스트 이름)를 찾지 못했을 때 발생하는 예외
System.out.println("오류: 서버 주소를 찾을 수 없습니다: " + config.getServerIp());
} catch (IOException e) {
// 서버가 꺼져있거나 네트워크 연결이 안 될 때 발생하는 예외
System.out.println("오류: 서버에 연결할 수 없습니다: " + e.getMessage());
}
// try-with-resources 블록이 끝나면 소켓과 스트림이 자동으로 닫힘.
}
/**
* 서버가 보낸 프로토콜 메시지(예: "10 30")를 해석해서 
* 사용자가 이해하기 쉬운 문장으로 화면에 출력함.
* (과제 요구사항: 프로토콜 기반 메시지 해석)
*/
private static void parseResponse(String response) {
// 서버가 응답 없이 연결을 끊었을 경우(null)를 대비.
if (response == null) {
System.out.println("서버로부터 응답이 없습니다.");
return;
}
// 응답 메시지(예: "10 30")를 공백 기준으로 분리.
StringTokenizer st = new StringTokenizer(response, " ");
if (!st.hasMoreTokens()) {
System.out.println("잘못된 서버 응답: " + response);
return;
}
// 첫 번째 조각(상태 코드)을 읽어옴
String code = st.nextToken();
// 상태 코드에 따라 다른 메시지를 출력함
switch (code) {
case "10": // "10"은 성공 코드.
// 두 번째 조각(결과값)을 가져와 출력함.
System.out.println("계산 결과: " + st.nextToken());
break;
case "20": // "20"은 0으로 나누기 오류 코드.
System.out.println("오류: 0으로 나눌 수 없습니다.");
break;
case "30": // "30"은 인자/형식 오류 코드.
System.out.println("오류: 인자(숫자)가 잘못되었습니다. (예: ADD 10 20)");
break;
case "40": // "40"은 연산자 오류 코드.
System.out.println("오류: 지원하지 않는 연산자입니다. (ADD, SUB, MUL, DIV만 가능)");
break;
default:
// "10", "20", "30", "40" 외의 코드가 오면 "알 수 없는 응답"으로 처리.
System.out.println("알 수 없는 서버 응답: " + response);
break;
}
}
}

SOURCE CODES - ConfigLoader:

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
/**
* 'server_info.dat' 설정 파일을 읽어오는 클래스.
* 클라이언트가 접속해야 할 서버의 IP와 포트번호를 이 파일에서 읽어옴.
*/
public class ConfigLoader {
// 파일이 없거나 잘못되었을 경우 사용할 기본 IP
private String serverIp = "localhost"; 
// 파일이 없거나 잘못되었을 경우 사용할 기본 포트임 (서버와 동일하게 9999로 설정)
private int port = 9999; 
/**
* 생성자.
* 객체가 생성될 때 바로 설정 파일을 읽도록 함.
* @param configFilePath 읽어올 설정 파일의 경로 (예: "server_info.dat")
*/
public ConfigLoader(String configFilePath) {
// 파일을 열고, 다 읽으면 자동으로 닫히도록 try-with-resources 구문을 사용
try (BufferedReader reader = new BufferedReader(new FileReader(configFilePath))) {
// 파일의 첫 번째 줄을 읽어옴
String line = reader.readLine();
if (line != null) {
// 공백을 기준으로 "localhost 9999" 같은 문자열을 분리함
String[] parts = line.split(" ");
// 정상적으로 2개(IP, 포트)로 나뉘었는지 확인
if (parts.length == 2) {
this.serverIp = parts[0];
// 문자열로 읽은 포트번호("9999")를 정수(9999)로 변환함
this.port = Integer.parseInt(parts[1]);
} else {
// 파일은 있으나 형식이 "IP 포트"가 아닌 경우임
System.out.println("설정 파일 형식이 잘못되었습니다. (예: 127.0.0.1 9999)");
throw new IOException("Invalid config format"); // 강제로 catch 블록으로 보냄
}
}
} catch (IOException | NumberFormatException e) {
// 아래 두 경우에 여기로 오게 됨:
// 1. 파일을 찾지 못했한 경우(IOException)
// 2. 포트가 숫자가 아닐 경우(NumberFormatException)
System.out.println("'" + configFilePath + "' 파일을 찾을 수 없거나 잘못되었습니다.");
System.out.println("기본값 (localhost:9999)으로 접속을 시도합니다.");
// 기본값(localhost, 9999)은 이미 설정되어 있으므로 별도 처리는 필요 없다.
}
}
// 외부(CalculatorClient)에서 IP를 가져갈 수 있도록 하는 메소드
public String getServerIp() {
return serverIp;
}
// 외부(CalculatorClient)에서 포트번호를 가져갈 수 있도록 하는 메소드
public int getPort() {
return port;
}
}


<img width="491" height="409" alt="image" src="https://github.com/user-attachments/assets/372beeef-29d3-4017-8430-2410e28d1847" />
<img width="484" height="389" alt="image" src="https://github.com/user-attachments/assets/9f8ce6c4-11f1-48ad-a696-f9d4139be2e8" />
<img width="473" height="458" alt="image" src="https://github.com/user-attachments/assets/dc1db171-c7d2-467d-a633-230ff2479d04" />
<img width="467" height="218" alt="image" src="https://github.com/user-attachments/assets/f6d72fdb-7793-47a6-88ce-146d90b38779" />
<img width="467" height="427" alt="image" src="https://github.com/user-attachments/assets/5260ca6a-b34b-4bdf-a6d5-13567f86de6f" />
<img width="475" height="217" alt="image" src="https://github.com/user-attachments/assets/54deb67a-e3be-40e1-8694-0e3c1cf1c2bc" />
<img width="473" height="566" alt="image" src="https://github.com/user-attachments/assets/e3b9ac3d-e806-4e40-add9-9dca422c7f96" />




