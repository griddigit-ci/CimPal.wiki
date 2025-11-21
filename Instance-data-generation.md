### The *Config* tab

Each of the spreadsheets have a *config* tab and in the config tab. The figure down below has the columns A, B and C which describes the prefix declaration in column A is the prefix, B is the namespace URI and the C is just a Boolean.

Column D is basically a list of all the tabs in the spreadsheet. So, these are not the class names but how the tabs are called. The column E points to the tab containing the information on the header items and depending on whether you are instantiating a CGMES v2.4, v3.0 or Network Code Profiles, they need to be adjusted.

If your tab name is not listed, CimPal will not print the information in such tab.

Please, note that Excel does not allow you to put long names in the tab names.

<img width="1134" height="868" alt="image1" src="https://github.com/user-attachments/assets/2659c6b2-cd20-4086-8229-f02f34ff2be1" />

### How to Populate a Template Tab

CimPal reads the RDFS artifact that ENTSO-E publishes which represents the schema. In other words, this artifact is a representation of how the data needs to be structured, and it is derived from the UML. With this information, CimPal creates the blue header per every tab in the figure down below.

- Row 1: it gives the class declaration. All the instances of this class in the XML will appear in this tab.

- Rows 2, 3, 4 and 5: information coming from the schema (RDFS). Things like the data type and the expected enumeration values as well as the cardinality (indicating which attributes are required) appear here.

- Row 6: still under development but it could indicate to which EIC Code some instantiations correspond to.

- Rows 7 and onwards: one has to put here the data that want to populate (copying it from other places or just invent it).

<img width="1472" height="524" alt="image2" src="https://github.com/user-attachments/assets/ab66e161-17c2-4be8-881f-47dce4b235db" />

### Workflows

#### Import schema (RDFS) and export empty XLS template

1.  Launch CimPal (the .exe file you download from [GitHub](https://github.com/griddigit-ci/CimPal))

    - Please, note that you need a Java installation in your machine

2.  Go to the tab "Generate Instance Data"

3.  Click on the "Create xlsx template from RDFS or dataset serialized in CIMXML" to open section

3.  Make sure that:

    - The method is set to "Advanced template"

    - The "Add instance data to template" box is unselected

    - The XML base is a valid URL.

      - This is just for the Excel template to work as a default namespace but it will not be exported.

      - When the CIMXML is exported, the declaration of the XML base is not retained.

      - This field may be interesting in future developments where CimPal can generate RDFS artifacts.

4.  Click on Create XLS template

<img width="871" height="693" alt="image_xml_template" src="https://github.com/user-attachments/assets/3a9c85fa-5ae8-42f6-b386-6761dbf862e8" />

5.  Select the RDFS that you want to (note that the ENTSO-E [Application Profile Library](https://www.entsoe.eu/data/cim/cim-for-grid-models-exchange/#_Application_Profiles_Library) contains all the CIM artifacts (SHACL and RDFS))

    - The Header RDFS must always be selected

    - Additionally, one can select several other RDFSs (i.e., AssessedElement, RemedialAction, etc.)

6.  Save the Excel template in a location.

7.  You have now an Excel template that you can use to populate the data.

    - You need to manually copy and paste the class name of the Header class from column D to column E first empty row

#### Importing Excel template, populating and export new CIMXML

1.  Launch CimPal (the .exe file you download from [GitHub](https://github.com/griddigit-ci/CimPal))

    - Please, note that you need a Java installation in your machine

2.  Go to the tab "Generate Instance Data"

4.  Click on the "Create CIMXML dataset based on xlsx template" to open section

5.  Make sure that:

    - The method is set to "Advanced template"

    - The "strip declaration of unused prefixes" is selected if you want just the used prefixes to be listed in the export

    - The "sorting options" is set according your preference.

    - The "Export extensions" to be selected if you have them in the template and you want to include it in the export

6.  Click on XLS template row -> Browse

    - You can select as many Excel templates files as you want

7.  Click on Create.

8.  Save the CIMXML in your preferred location.

    - If you selected, for instance, two XLS templates in step 4, CimPal will produce two CIMXML files.