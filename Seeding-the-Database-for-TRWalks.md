<html>
<body>
<!--StartFragment--><ol>
<li>Populate the <code>Difficulties</code>, <code>Regions</code>, and <code>Walks</code> tables.</li>
<li>Ensure your database matches the structure and data used in the learning materials.</li>
</ol>
<hr>
<h2>Prerequisites</h2>
<p>Ensure you have the following:</p>
<ul>
<li>SQL Server Management Studio (SSMS) installed.</li>
<li>The database and tables created as per the project instructions.</li>
<li>Proper column names and data types matching the script.</li>
<li>The database named <strong>TRWalksDb</strong>.</li>
</ul>
<p>If you have deviations in naming conventions, make necessary adjustments to the script.</p>
<hr>
<h2>The Script</h2>
<p>The seeding script performs the following tasks:</p>
<ol>
<li><strong>Clears Existing Data:</strong> Deletes all rows from the <code>Difficulties</code>, <code>Regions</code>, and <code>Walks</code> tables.</li>
<li><strong>Populates Difficulties:</strong> Inserts predefined difficulty levels (e.g., Easy, Medium, Hard).</li>
<li><strong>Populates Regions:</strong> Inserts sample regions, each with a code, name, and optional image URL.</li>
<li><strong>Populates Walks:</strong> Adds 15 walks with sample descriptions, lengths, and difficulty levels.</li>
</ol>
<hr>
<h3>Instructions</h3>
<ol>
<li><strong>Open SQL Server Management Studio</strong>
<ul>
<li>Connect to your database server.</li>
<li>Select the <strong>TRWalksDb</strong> database.</li>
</ul>
</li>
<li><strong>Run the Script</strong>
<ul>
<li>Copy the script into a new query window.</li>
<li>Execute the script to clean and populate the database tables.</li>
</ul>
</li>
<li><strong>Verify the Results</strong>
<ul>
<li>The tables should contain the following records:
<ul>
<li><strong>Difficulties Table:</strong> 3 entries (Easy, Medium, Hard).</li>
<li><strong>Regions Table:</strong> 6 entries (e.g., Tomsk City, Ob River).</li>
<li><strong>Walks Table:</strong> 15 entries with varying difficulties and regions.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h3>Troubleshooting</h3>
<ul>
<li><strong>Column/Database Name Mismatches:</strong> If you encounter errors, verify that your table and column names match those in the script. Adjust the script as necessary to align with your database schema.</li>
<li><strong>Script Errors:</strong> Ensure the script is executed in the correct database context. Use <code>USE TRWalksDb;</code> at the start of your script to set the context.</li>
</ul>
<hr>
<h2>Example Tables and Data</h2>
<h3>Difficulties Table</h3>

Id | Name
-- | --
1a1f1f7a-c8c5-4b5b-9e8d-70897bfc1c71 | Hard
7e5a7bb9-523e-4b09-8b4f-7fa109d111a3 | Easy
3c2a7fdd-22b8-4b39-9b9d-4b929ecdd9fc | Medium

<html>
<body>
<!--StartFragment--><h3>Regions Table</h3>

Id | Code | Name | RegionImageUrl
-- | -- | -- | --
d8f8177a-a123-4e5d-9b67-8b08a72f6ef3 | TMS | Tomsk City | https://example.com/images/tomsk_city.jpg
2b81c778-2fc5-4a44-a488-d771f58999f5 | OBR | Ob River | https://example.com/images/ob_river.jpg
96ccf99b-f8c6-4b6a-b234-48d4a0fbe4e1 | VNZ | Voskresensk Hill | NULL
b781f2a5-4468-4f4a-a8b3-f1a889f238d7 | SCB | Siberian Botanical Garden | NULL
e23a9d37-a982-41a5-8723-c571d0199bff | LNI | Lagerny Garden | NULL
a1d4e987-2af2-4e34-812d-50445cc02bb1 | SPL | Spaso-Preobrazhensky Cathedral | https://example.com/images/cathedral.jpg


<!-- notionvc: 466c8950-e2be-4b9d-b2c1-b7cc2ac28ebf --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3>Walks Table</h3>

Id | Name | Description | LengthInKm | WalkImageUrl | DifficultyId | RegionId
-- | -- | -- | -- | -- | -- | --
b2a8179b-8e5b-491a-9b1c-408f423dd7f2 | Tomsk Historical Walk | Explore the historical streets of Tomsk. | 3.2 | https://example.com/images/tomsk_history.jpg | 7e5a7bb9-523e-4b09-8b4f-7fa109d111a3 | d8f8177a-a123-4e5d-9b67-8b08a72f6ef3
cc67e7ab-72e6-4cfa-92cb-8d117af839a5 | Ob River Promenade | Scenic walk along the Ob River. | 5.5 | https://example.com/images/ob_promenade.jpg | 3c2a7fdd-22b8-4b39-9b9d-4b929ecdd9fc | 2b81c778-2fc5-4a44-a488-d771f58999f5
... | ... | ... | ... | ... | ... | ...


<!-- notionvc: b32198a6-c8d0-4469-b0f5-71e09b3e09a7 --><!--EndFragment-->
</body>
</html>

<!-- notionvc: ede9392c-d8e2-42e2-9066-6e834eeb4ac0 --><!--EndFragment-->
</body>
</html>