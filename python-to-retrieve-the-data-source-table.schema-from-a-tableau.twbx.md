Retrieving detailed information such as data source, table, and schema from a Tableau Packaged Workbook (.twbx) file in Python can be challenging, as the .twbx file is a packaged workbook containing compressed data and metadata. However, you can attempt to extract some information using the Tableau Document API, which is a Python library provided by Tableau for working with Tableau workbook files.

Here's a simple example using the Tableau Document API in Python. Make sure you have the tableau_api_lib library installed, which includes the Document API.

Check codes

Replace 'path/to/your/file.twbx' with the actual path to your .twbx file.

Note: This script provides a basic example and may not cover all possible scenarios. The structure of .twbx files can change with different Tableau versions. For more advanced scenarios, you may need to explore the Tableau Document API further or consider other Tableau-related tools and libraries.