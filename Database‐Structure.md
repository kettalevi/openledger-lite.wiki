`<html><body>
<!--StartFragment--><html><head></head><body><h1>🗄️ Database Structure</h1><hr><h2>Tables Overview</h2><h3>users</h3><p>Stores system users.</p>
Column | Type
-- | --
id | INT
name | VARCHAR
email | VARCHAR
password | VARCHAR

<hr><h3>income_sources</h3><p>Stores income categories/sources.</p><hr><h3>income</h3><p>Stores all income transactions.</p><hr><h3>expense_categories</h3><p>Stores expense categories.</p><hr><h3>expenses</h3><p>Stores expense transactions.</p><hr><h2>🔗 Relationships</h2><ul><li><p>income → income_sources</p></li><li><p>expenses → expense_categories</p></li><li><p>income/expenses → users</p></li></ul><hr><h2>💡 Design Philosophy</h2><ul><li><p>Keep structure simple</p></li><li><p>Enable future scalability</p></li><li><p>Support reporting and analytics</p></li></ul></body></html><!--EndFragment-->
</body>
</html>`