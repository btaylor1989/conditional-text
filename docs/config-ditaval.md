# Configure the Ditaval

The ditaval defines how the CCMS should process conditional profiling attributes.

## Configure the Ditaval for the Internal Version <span id = "config-internal-ditaval">

Complete the following steps to create a ditaval that includes content with attributes = int.  This configuration is for the *internal* version of the output. To create a ditaval that excludes content with permissions = int (the external version of the output), see [Configure the Ditaval for the External Version](#config-external-ditaval).

1. Create a ditaval as described in [Create a Ditaval](./create-ditaval.md).
2. Open the ditaval in Edit mode if it is not already open.
3. Click inside the **val** element.
4. Press **Enter** to display a list of valid tags. Select **prop** from the list.
5. Select **Add Attribute** from the **Attributes** menu and add the following attributes:
     a. action = include
     b. att = permissions
     c. val = int

     This configuration sets the ditaval to include all content tagged with the attribute "permissions = internal".

6. Click **View Topic in XML Mode**. The XML for the val element should appear as follows:
    ```
    <prop action="include" att="permissions" val="int">
    </prop>
    ```
7. Click **Add** in the **Attributes** menu.
8. Click **Check In** near the top of the page to check the topic in.
9. In the **Check In** window, optionally enter a description of the changes to the file and click **Check In**.
10. In the bookmap, set the **bookrestriction** attribute to **Internal**.
11. Click **Generate Output** to create an output of the content.
12. Click **Add Ditaval** and add the ditaval you created.
13. Click **OK**.
14. Click **Generate**.
15. Review the output to ensure the content is filtered according to the ditaval's rules. For example, the internal version of the output should contain content tagged with "permissions = int".

## Configure the Ditaval for the External Version <span id = "config-external-ditaval">

Complete the following steps to create a ditaval that excludes content with attributes = int.  This configuration is for the *external* version of the output. To create a ditaval that includes content with permissions = int (the internal version of the output), see [Configure the Ditaval for the Internal Version](#config-internal-ditaval).

1. Create a ditaval as described in [Create a Ditaval](./create-ditaval.md).
2. Open the ditaval in Edit mode if it is not already open.
3. Click inside the **val** element.
4. Press **Enter** to display a list of valid tags. Select **prop** from the list.
5. Select **Add Attribute** from the **Attributes** menu and add the following attributes:
     a. action = exclude
     b. att = permissions
     c. val = int

     This configuration sets the ditaval to exclude all content tagged with the attribute "permissions = internal".

6. Click **View Topic in XML Mode**. The XML for the val element should appear as follows:
    ```
    <prop action="exclude" att="permissions" val="int">
    </prop>
    ```
7. Click **Add** in the **Attributes** menu.
8. Click **Check In** near the top of the page to check the topic in.
9. In the **Check In** window, optionally enter a description of the changes to the file and click **Check In**.
10. In the bookmap, set the **bookrestriction** attribute to **External**.
11. Click **Generate Output** to create an output of the content.
12. Click **Add Ditaval** and add the ditaval you created.
13. Click **OK**.
14. Click **Generate**.
15. Review the output to ensure the content is filtered according to the ditaval's rules. For example, the external version of the output should filter out content tagged with "permissions = int".
