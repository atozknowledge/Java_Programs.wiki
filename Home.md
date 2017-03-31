index.html
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Home</title>
</head>
<body>
	
		<center>
			<img src="image\scb.png" alt="scb"
				style="width: 150px; height: 100px;">
			<h2>
				Welcome To EDM - EBBS <a href="ops.html">Click Here</a>
			</h2>
		</center>
	
</body>
</html>

mkdir.html

<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>

	<form action="mkdir.jsp" method="post">
		<a href="index.html">Home</a>&nbsp; &nbsp;<a href="ops.html">Back</a>
		<br> 
		Directory Name :<input type="text" name="dir" />
		Name Node IP :<input type="text" name="NNIP" />
		<input type="submit" />
			
			

	</form>	
</body>
</html>

mkdir.jsp

<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Create Dir</title>
</head>
<body>


<%@ page import = "java.io.BufferedOutputStream" %>
<%@ page import = "java.io.FileOutputStream"%>
<%@ page import = "java.io.IOException"%>
<%@ page import = "java.io.InputStream"%>
<%@ page import = "java.io.OutputStream" %>

<%@ page import = "org.apache.hadoop.conf.Configuration" %>
<%@ page import = "org.apache.hadoop.conf.Configured" %>
<%@ page import = "org.apache.hadoop.fs.FileSystem" %>
<%@ page import = "org.apache.hadoop.fs.Path" %>
<%@ page import = "org.apache.hadoop.io.IOUtils" %>
<%@ page import = "org.apache.hadoop.util.Tool" %>
<%@ page import = "org.apache.hadoop.util.ToolRunner" %>
<%
		Configuration conf = new Configuration();
		String NNIP =request.getParameter("NNIP");
		conf.set("fs.defaultFS", "hdfs://"+NNIP+":8020");
		conf.set("fs.hdfs.impl",org.apache.hadoop.hdfs.DistributedFileSystem.class.getName());

		FileSystem fileSystem = FileSystem.get(conf);
		String dir=request.getParameter("dir"); 
		Path path = new Path(dir);
		if (fileSystem.exists(path)) {
			
			out.print("Dir " + dir + " already exists!");
			return;
		}

		fileSystem.mkdirs(path);
		System.out.println("Dir Created");
		fileSystem.close();
		out.print("Dir " + dir + " Created");
%>
</body>
</html>

ops.html

<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Operation</title>
</head>
<body>
<a href="index.html">Home</a>
<h3>Choose the Operation</h3>
<FORM name="f1"> 
<SELECT name="s1"> 
<OPTION value="viewfile.html">read file
<OPTION value="mkdir.html">Mkdir
</SELECT> 
<INPUT type="button" name="go" value="Go!" onClick="window.location=document.f1.s1.options[document.f1.s1.selectedIndex].value">
</FORM> 
 

</body>
</html>

tab.html

<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
	<form action="tab.jsp" method="post">

		<br> File Name :<input type="text" name="demo" /> <input
			type="submit" />
	</form>

</body>
</html>

tab.jsp

<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
	pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<style>
table, th, td {
    border: 1px solid blue;
   border-collapse: collapse;
    
}
th, td {
    padding: 15px;
}

<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
</style>
</head>

<body>

	<%@ page import="java.io.BufferedReader"%>
	<%@ page import="java.io.FileReader"%>
	<%@ page import="java.io.IOException"%>
	<%
BufferedReader br = null;

		try {

			String sCurrentLine;
			String demo = request.getParameter("demo");
			//br = new BufferedReader(new FileReader("C://Users//1537853//Desktop//webapp//ebbsdev_ae_fatinfo.FATINFO.D2016159.T020643445.R001786"));
			br = new BufferedReader(new FileReader(demo));
			out.println("<table>");
			
			while ((sCurrentLine = br.readLine()) != null) {
				out.println("<tr>");
				String[] strArray = sCurrentLine.split("");
				
				
			    for (String val : strArray) {
				    	if (val.equalsIgnoreCase("")) {
							out.println("<td>" + "EMPTY" + "</td>");
						} else {

							out.println("<td>" + val + "</td>");
						}
				    	
				    }
			   }
			 	out.println("</tr>" );
				out.println("</table>");
			
		} catch (IOException e) {
			e.printStackTrace();
		} finally {
			try {
				if (br != null)br.close();
			} catch (IOException ex) {
				ex.printStackTrace();
			}
		}
%>

</body>
</html>

viewfile.html

<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>View File</title>
<link rel="stylesheet" href="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.4/themes/smoothness/jquery-ui.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.4/jquery-ui.min.js"></script>
  
  <script>
  $(document).ready(function() {
    $("#datepicker").datepicker();
  });
  </script>
</head>
<body>
<form name="f1" action="viewfile.jsp" method="post">
<a href="index.html">Home</a>&nbsp; &nbsp;<a href="ops.html">Back</a>
<br>
<!-- File Name and Path :<input type="text" name="viewfile" /> -->
Name Node IP :<input type="text" name="NNIP" />
<input type="submit" />
<p>Source</p>
<SELECT name="s1"> 
<OPTION value="viewfile.html">ebbsdev
<OPTION value="mkdir.html">scidev
<OPTION value="mkdir.html">otp
</SELECT> 
<INPUT type="button" name="go" value="Go!" onClick="window.location=document.f1.s1.options[document.f1.s1.selectedIndex].value">
<p>Country</p>
<SELECT name="s2"> 
<OPTION value="viewfile.html">au
<OPTION value="mkdir.html">ae
<OPTION value="mkdir.html">bh
</SELECT> 
<INPUT type="button" name="go" value="Go!" onClick="window.location=document.f1.s1.options[document.f1.s2.selectedIndex].value">
<p>Partition Date</p>
<input type="text" name="calendar" id="datepicker" />
Partition Number :<input type="text" name="partition" />
</form>
</body>
</html>

viewfile.jsp

<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
	pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<style>
table,th,td {
	border: 1px solid blue;
	border-collapse: collapse;
}

th,td {
	padding: 5px;
}
<
meta
 
http-equiv
="Content-Type"
 
content
="text/html;charset=ISO-8859-1"
>
<
title
>
View
 
File
</title
>
</style>
</head>
<body>
	<%@ page import="java.io.File"%>
	<%@ page import="java.io.BufferedOutputStream"%>
	<%@ page import="java.io.FileOutputStream"%>
	<%@ page import="java.io.IOException"%>
	<%@ page import="java.io.InputStream"%>
	<%@ page import="java.io.OutputStream"%>
	<%@ page import="java.io.BufferedReader"%>
	<%@ page import="java.io.InputStreamReader"%>
	<%@ page import="org.apache.hadoop.conf.Configuration"%>
	<%@ page import="org.apache.hadoop.conf.Configured"%>
	<%@ page import="org.apache.hadoop.fs.FileSystem"%>
	<%@ page import="org.apache.hadoop.fs.Path"%>
	<%@ page import=" java.io.FileReader"%>
	<%@ page import="org.apache.hadoop.io.IOUtils"%>
	<%@ page import="org.apache.hadoop.util.Tool"%>
	<%@ page import="org.apache.hadoop.util.ToolRunner"%>
	<%@ page import="org.apache.hadoop.fs.FSDataInputStream"%>

	<%
		try {
			Configuration conf = new Configuration();
			String NNIP = request.getParameter("NNIP");
			conf.set("fs.defaultFS", "hdfs://" + NNIP + ":8020");
			conf.set("fs.hdfs.impl",
					org.apache.hadoop.hdfs.DistributedFileSystem.class
							.getName());

			FileSystem fileSystem = FileSystem.get(conf);
			String viewfile = request.getParameter("viewfile").trim();

			Path path = new Path(viewfile);
			if (!fileSystem.exists(path)) {

				out.println("File " + viewfile + " does not exists");
				return;
			} else {
				BufferedReader br = new BufferedReader(
						new InputStreamReader(fileSystem.open(path)));
				try {
					String line;

					out.println("<table>");
					while ((line = br.readLine()) != null) {
						out.println("<tr>");
						String[] strArray = line.split("");
						for (String val : strArray) {
							if (val.equalsIgnoreCase("")) {
								out.println("<td>" + "EMPTY" + "</td>");
							} else {

								out.println("<td>" + val + "</td>");
							}
						}
					}
					out.println("</tr>");
					out.println("</table>");

				} finally {
					br.close();
				}
			}
		} catch (Exception e) {
			out.print(e);
		}
	%>
</body>
</html>

