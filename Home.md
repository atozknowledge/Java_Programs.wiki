{
	"Feilds": ["Columname:name", "Columntype:varchar(20)", "Columnlength:10", "Columnprecision:yes", "Columnscale:scale", "Columnsequence:seq", "Columnnullable:columnnull"],
	"TableName": "execution",
	"PrimaryKey": "y",
	"SnapDate": "dd"
}


{"Feilds":["Columname:name","Columntype:varchar(20)","Columnlength:10","Columnprecision:yes","Columnscale:scale","Columnsequence:seq","Columnnullable:columnnull"],"TableName":"execution","PrimaryKey":"y","SnapDate":"dd"}

import java.sql.*; 
import java.io.FileWriter; 
import java.io.IOException; 
import java.io.BufferedReader; 
import java.io.FileReader; 
import java.io.IOException;

import org.json.simple.JSONArray; 
import org.json.simple.JSONObject;

public class OracleJson {

@SuppressWarnings("unchecked")
public static void main(String args[]) {

    try {

        Class.forName("com.mysql.jdbc.Driver");
        Connection con = DriverManager.getConnection(
        		"jdbc:mysql://localhost:3306/test","root","root");
        Statement stmt = con.createStatement();
        ResultSet rs = stmt.executeQuery("select * from demo");
        while (rs.next()){
            System.out.println(rs.getString(1) + "  " + rs.getString(2)
                    + "  " + rs.getString(3) + " " + rs.getString(4) + " "
                    + rs.getString(5) + " " + rs.getString(6) + " "
                    + rs.getString(7) + " " + rs.getString(8) + " "
                    + rs.getString(9) + " " + rs.getString(10));
    System.out.println("JSON Starts...........................");
        JSONObject obj = new JSONObject();
        obj.put("TableName", rs.getString(1));

        JSONArray company = new JSONArray();
         company.add("Columname:" + "" + rs.getString(2) + "");
         company.add("Columntype:" + "" + rs.getString(3) + "");
         company.add("Columnlength:" + "" + rs.getString(4) + "");
         company.add("Columnprecision:" + "" + rs.getString(5) + "");
         company.add("Columnscale:" + "" + rs.getString(6) + "");
         company.add("Columnsequence:" + "" + rs.getString(7) + "");
         company.add("Columnnullable:" + "" + rs.getString(8) + "");
         
        obj.put("Feilds", company);

        obj.put("PrimaryKey", rs.getString(9));
        obj.put("SnapDate", rs.getString(10));
        try (FileWriter file = new FileWriter("C:\\Users\\sbgowtham\\Desktop\\JsonParser\\output.json")) 
        {
            file.write(obj.toJSONString());
            System.out
                    .println("Successfully Copied JSON Object to File...");
            System.out.println("\nJSON Object: " + obj);
        }
        }
        con.close();

    } catch (Exception e) {
        System.out.println(e);
    }

}
}


