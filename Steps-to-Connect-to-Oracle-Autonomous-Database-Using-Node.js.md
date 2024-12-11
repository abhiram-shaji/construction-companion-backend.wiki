### Steps to Connect to Oracle Autonomous Database Using Node.js

1. **Download and Prepare Wallet**  
   - Download `wallet.zip` from your Oracle Cloud Database instance.  
   - Unzip the file and move `tnsnames.ora`, `sqlnet.ora`, and `cwallet.sso` to your Instant Client's `network/admin` directory.  
     Example: `C:\oracle\instantclient_23_6\network\admin`.

2. **Install Requirements**  
   - Install the Oracle Instant Client.  
   - Install the `oracledb` package in your Node.js project:  
     ```bash
     npm install oracledb
     ```

3. **Test Connection**  
   Create a file `testConnection.js` and add this code:
   ```javascript
   const oracledb = require('oracledb');

   // Set the path to your Oracle Instant Client
   oracledb.initOracleClient({ libDir: 'C:\\oracle\\instantclient_23_6' });

   async function testConnection() {
     let connection;
     try {
       connection = await oracledb.getConnection({
         user: "ADMIN", // Replace with your DB username
         password: "YourPassword", // Replace with your DB password
         connectString: "constructiondb_high" // Replace with your tnsnames.ora alias
       });

       console.log("Connected successfully!");

       const result = await connection.execute("SELECT 'Hello from Oracle!' AS message FROM dual");
       console.log(result.rows[0][0]); // Should print: Hello from Oracle!
     } catch (err) {
       console.error("Error connecting to the database:", err);
     } finally {
       if (connection) {
         await connection.close();
       }
     }
   }

   testConnection();
   ```

4. **Run the Test**  
   Execute the script:  
   ```bash
   node testConnection.js
   ```
   - On success:  
     ```
     Connected successfully!
     Hello from Oracle!
     ```
   - On failure, check your wallet setup, credentials, and `libDir` path.

That's it! You're connected to your Oracle Autonomous Database.