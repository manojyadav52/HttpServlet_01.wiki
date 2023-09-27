Welcome to the HttpServlet_01 wiki!



package j.v.m;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class SecondProg extends HttpServlet {
	
	public void service(HttpServletRequest req, HttpServletResponse res) throws IOException
	{
		int x=Integer.parseInt(req.getParameter("num1"));
		int y=Integer.parseInt(req.getParameter("num2"));
		int z=x-y;
		
		PrintWriter pw=res.getWriter();
		pw.println("the subtract value is:"+z);
	}

}


//here is html code 



<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
<form method="post" action="this">
<h1>we are learning Advance java without Database</h1>

Enter 1st Value:<input type="text" name="num1"><br><br>
Enter 2nd Value:<input type="text" name="num2"><br><br>
<input type="submit" name="btn" value="subtract">
</form>

</body>
</html>


// here is xml code



<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" id="WebApp_ID" version="4.0">
  <display-name>Project_Dynamic_03</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
  </welcome-file-list>
  
<servlet>
<servlet-name>SecondProg</servlet-name>
<servlet-class>j.v.m.SecondProg</servlet-class>
</servlet>

<servlet-mapping>
<servlet-name>SecondProg</servlet-name>
<url-pattern>/this</url-pattern>
</servlet-mapping>
 
</web-app>
