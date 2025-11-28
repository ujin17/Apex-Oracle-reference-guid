# Apex-Oracle-reference-guid


import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import java.sql.*;

public class DBValidationTest {

    WebDriver driver;
    String expectedName = "John Doe";
    String expectedEmail = "john@test.com";

    @BeforeClass
    public void setup() {
        driver = new ChromeDriver();
        driver.manage().window().maximize();
    }

    @Test
    public void testDataStoredInDatabase() throws Exception {

        // ------------------------------
        // 1. Selenium actions – Fill form
        // ------------------------------

        driver.get("http://your-app-url.com/register");

        driver.findElement(By.id("name")).sendKeys(expectedName);
        driver.findElement(By.id("email")).sendKeys(expectedEmail);
        driver.findElement(By.id("submitBtn")).click();

        Thread.sleep(2000); // Wait for DB insert (use WebDriverWait ideally)

        // ------------------------------
        // 2. Connect to Database
        // ------------------------------
        Connection conn = getConnectionToOracle();    // OR getConnectionToMySQL()

        // ------------------------------
        // 3. Execute SQL query
        // ------------------------------

        String query = "SELECT name, email FROM users WHERE email = ?";
        PreparedStatement stmt = conn.prepareStatement(query);
        stmt.setString(1, expectedEmail);

        ResultSet rs = stmt.executeQuery();

        // ------------------------------
        // 4. Assertions – Validate DB data
        // ------------------------------
        Assert.assertTrue(rs.next(), "❌ No record found in database!");

        String actualName = rs.getString("name");
        String actualEmail = rs.getString("email");

        Assert.assertEquals(actualName, expectedName, "❌ Name mismatch!");
        Assert.assertEquals(actualEmail, expectedEmail, "❌ Email mismatch!");

        System.out.println("✅ Database validation passed!");

        // Close connections
        rs.close();
        stmt.close();
        conn.close();
    }

    // ------------------------------
    // DB CONNECTION METHODS
    // ------------------------------

    // ✔️ Use this if you have ORACLE DB
    public Connection getConnectionToOracle() throws SQLException {
        String url = "jdbc:oracle:thin:@localhost:1521:ORCL"; 
        String user = "yourUser";
        String pass = "yourPassword";
        return DriverManager.getConnection(url, user, pass);
    }

    // ✔️ Use this if you have MYSQL DB
    public Connection getConnectionToMySQL() throws SQLException {
        String url = "jdbc:mysql://localhost:3306/myapp";
        String user = "root";
        String pass = "password123";
        return DriverManager.getConnection(url, user, pass);
    }

    @AfterClass
    public void tearDown() {
        driver.quit();
    }
}
