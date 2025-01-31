<html>
<body>
<!--StartFragment--><h1>Entity Framework Core Migrations for TRWalks Project</h1>
<h2>Overview</h2>
<p>In the TRWalks project, we use Entity Framework Core to create and manage the database structure. This guide explains how to set up and apply migrations to create the necessary database, tables, and relationships for the TRWalks API.</p>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>The TRWalks project is set up with Entity Framework Core.</li>
<li>The <strong>DBContext</strong> and <strong>Domain Models</strong> (e.g., <code>Region</code>, <code>Walk</code>, <code>Difficulty</code>) are defined.</li>
<li>A valid <strong>Connection String</strong> is configured in the <code>appsettings.json</code> file.</li>
</ul>
<hr>
<h2>Step-by-Step Instructions</h2>
<h3>1. Open Package Manager Console</h3>
<ol>
<li>In Visual Studio, navigate to:
<ul>
<li><strong>Tools</strong> → <strong>NuGet Package Manager</strong> → <strong>Package Manager Console</strong>.</li>
</ul>
</li>
<li>The Package Manager Console window will appear at the bottom of the IDE.</li>
</ol>
<hr>
<h3>2. Add an Initial Migration</h3>
<p>Run the following command in the <strong>Package Manager Console</strong>:</p>
<pre><code>Add-Migration &quot;InitialMigration&quot;

</code></pre>
<ul>
<li>Replace <code>&quot;InitialMigration&quot;</code> with a descriptive name if needed.</li>
<li><strong>What this does</strong>:
<ul>
<li>Reads the <code>DBContext</code> and your <code>Domain Models</code>.</li>
<li>Generates a migration file in the <strong>Migrations</strong> folder.</li>
<li>Includes SQL table creation logic for your models (e.g., <code>Regions</code>, <code>Walks</code>, <code>Difficulties</code>).</li>
</ul>
</li>
</ul>
<hr>
<h3>3. Review the Generated Migration</h3>
<ul>
<li>Navigate to the <strong>Migrations</strong> folder in the TRWalks project.</li>
<li>Open the migration file (e.g., <code>2024MMDD_InitialMigration.cs</code>).</li>
<li>Confirm the file contains:
<ul>
<li>Tables for your domain models (<code>Regions</code>, <code>Walks</code>, <code>Difficulties</code>).</li>
<li>Columns reflecting the properties in your domain models.</li>
<li>Relationships between tables (e.g., foreign keys).</li>
</ul>
</li>
</ul>
<hr>
<h3>4. Apply the Migration to the Database</h3>
<p>Run the following command to create the database and tables in SQL Server:</p>
<pre><code>Update-Database

</code></pre>
<ul>
<li><strong>What this does</strong>:
<ul>
<li>Reads the migration file.</li>
<li>Connects to your SQL Server instance (using the connection string).</li>
<li>Creates the database (if not present) and the necessary tables, columns, and relationships.</li>
</ul>
</li>
</ul>
<hr>
<h3>5. Verify the Database</h3>
<ol>
<li>Open SQL Server Management Studio (SSMS) or your preferred database tool.</li>
<li>Refresh the server and expand the <strong>Databases</strong> node.</li>
<li>Locate the new database (e.g., <code>TRWalksDB</code>).</li>
<li>Expand the database to view its tables and verify the schema matches your domain models.</li>
</ol>
<hr>
<h2>Key Commands for TRWalks</h2>

Command | Description
-- | --
<code>Add-Migration "MigrationName" </code>| Creates a new migration file reflecting changes in the domain or DBContext.
<code>Update-Database </code>| Applies the latest migration to the database, creating or updating the schema.


<!-- notionvc: 46bedd37-bf91-49c0-8426-c39a77146f15 --><!--EndFragment-->
</body>
</html>
















