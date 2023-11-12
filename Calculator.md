Welcome to the Calculator_Network wiki!
### it works for calculating +,-,*,/ with newtork in java
below is my code 

# It is code for client

import java.io.*;
import java.net.*;
import java.util.*;

public class ClientEx {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		BufferedReader in = null;
		BufferedWriter out = null;
		Socket socket = null;
		Scanner scanner = new Scanner(System.in);
		try {
			socket = new Socket("localhost", 9999);
			in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
			out = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()));
			while (true) {
				System.out.println("계산식(빈칸으로 띄어 입력, 예:24 + 42)>>");
				String outputMessage = scanner.nextLine();
				if (outputMessage.equalsIgnoreCase("bye")) {
					out.write(outputMessage + "\n");
					out.flush();
					break;
				}
				out.write(outputMessage + "\n");
				out.flush();
				String inputMessage = in.readLine();
				System.out.println("계산 결과: " + inputMessage);
			}
		} catch (IOException e) {
			System.out.println(e.getMessage());
		} finally {
			try {
				scanner.close();
				if (socket != null)
					socket.close();
			} catch (IOException e) {
				System.out.println("서버와 채팅 중 오류가 발생했습니다.");
			}
		}
	}

}

# Also it is code for server
import java.io.*;
import java.net.*;
import java.util.*;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ServerEx {

    public static class Calc implements Runnable {
        private BufferedReader in;
        private BufferedWriter out;
        private Socket socket;

        public Calc(Socket socket) {
            this.socket = socket;
            try {
                this.in = new BufferedReader(
                        new InputStreamReader(socket.getInputStream()));
                this.out = new BufferedWriter(
                        new OutputStreamWriter(socket.getOutputStream()));
            } catch (IOException e) {
                System.out.println("입출력 스트림을 생성하는 중 오류가 발생했습니다.");
            }
        }

        public static String calculation(String exp) {
            StringTokenizer st = new StringTokenizer(exp, " ");
            if (st.countTokens() != 3)
                return "Too many arguments";
            String res = "";
            int op1 = Integer.parseInt(st.nextToken());
            String opcode = st.nextToken();
            int op2 = Integer.parseInt(st.nextToken());
            if(op2 == 0)
            {
            	return "divided by zero";
            }
            switch (opcode) {
                case "+":
                    res = Integer.toString(op1 + op2);
                    break;
                case "-":
                    res = Integer.toString(op1 - op2);
                    break;
                case "*":
                    res = Integer.toString(op1 * op2);
                    break;
                case "/":
                    res = Integer.toString(op1 / op2);
                    break;
                default:
                    res = "error";
            }
            return res;
        }

        public void run() {
            System.out.println("연결되었습니다.");
            try {
                while (true) {
                    String inputMessage = in.readLine();
                    if (inputMessage == null || inputMessage.equalsIgnoreCase("bye")) {
                        System.out.println("클라이언트에서 연결을 종료하였음");
                        break;
                    }
                    System.out.println(inputMessage);

                    String result = calculation(inputMessage);
                    if (result.equalsIgnoreCase("divided by zero"))
                    	out.write("divided by zero\n");
                    else if (result.equalsIgnoreCase("Too many arguments"))
                    	out.write("Too many arguments\n");
                    out.write(result + "\n");
                    out.flush();
                }
            } catch (IOException e) {
                System.out.println(e.getMessage());
            } finally {
                try {
                    if (socket != null)
                        socket.close();
                } catch (IOException e) {
                    System.out.println("클라이언트와 채팅 중 오류가 발생했습니다.");
                }
            }
        }
    }

    public static void main(String[] args) throws Exception {
        ServerSocket listener = null;

        listener = new ServerSocket(9999);
        System.out.println("연결을 기다리고 있습니다");
        ExecutorService pool = Executors.newFixedThreadPool(20);
        while (true) {
            Socket sock = listener.accept();
            pool.execute(new Calc(sock));
        }
    }
}

