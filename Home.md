import java.sql.*;
import java.io.FileWriter;
import java.io.IOException;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

import org.json.simple.JSONArray;
import org.json.simple.JSONObject;

public class OracleJson {

	public static void main(String args[]) {

		try {

			Class.forName("oracle.jdbc.driver.OracleDriver");
			Connection con = DriverManager.getConnection(
					"jdbc:oracle:thin:@localhost:1521:xe", "system", "oracle");
			Statement stmt = con.createStatement();
			ResultSet rs = stmt.executeQuery("select * from demo");
			while (rs.next())
				System.out.println(rs.getString(1) + "  " + rs.getString(2)
						+ "  " + rs.getString(3) + " " + rs.getString(4) + " "
						+ rs.getString(5) + " " + rs.getString(6) + " "
						+ rs.getString(7) + " " + rs.getString(8) + " "
						+ rs.getString(9) + " " + rs.getString(10));
			JSONObject obj = new JSONObject();
			obj.put("TableName", rs.getInt(1));

			JSONArray company = new JSONArray();
			company.add("Columname:" + "" + rs.getInt(2) + "");
			/*
			 * company.add("Columname: eBay");
			 * company.add("Columntype: Paypal");
			 * company.add("Columnlength: Google");
			 * company.add("Columnprecision: Google");
			 * company.add("Columnscale: Google");
			 * company.add("Columnsequence: Google");
			 * company.add("Columnnullable: Google");
			 */
			obj.put("Feilds", company);

			obj.put("PrimaryKey", "crunchify.com");
			obj.put("SnapDate", "App Shah");
			try (FileWriter file = new FileWriter(
					"C:\\Users\\1537853\\Desktop\\JsonParser\\output.json")) {
				file.write(obj.toJSONString());
				System.out
						.println("Successfully Copied JSON Object to File...");
				System.out.println("\nJSON Object: " + obj);
			}
			con.close();

		} catch (Exception e) {
			System.out.println(e);
		}

	}
}
