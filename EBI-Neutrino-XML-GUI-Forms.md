The EBI Neutrino GUI are defined using xml, this XML Files can be found in the Resource Folder.  **./EBINeutrinoROOT/resources/views** there are files like this:

_Example_

    <?xml version="1.0" encoding="utf-8"?>
    <visualpanel name="Activity" visualproperties="true" bean="org.modules.views.EBICRMCompanyActivityView" >
        <panel name="gnActivity" title="EBI_LANG_C_PANEL_ACTIVITY" Location="10,19" Size="878,276"> 
             <label name="activityName" title="EBI_LANG_NAME" Location="10,20" Size="106,25"/>
             <textfield name="activityNameText" tabindex="1" Location="120,20" Size="290,25"/>
             <label name="activityType" title="EBI_LANG_TYPE" Location="10,50" Size="106,25"/>
             .....
             ... 
             ..  
   
The property name describe the variable used to identify the component, the visualpanel name property describe the namespace which we can than identify the component in our code using : `Activity.activityName` 

We can use the title tag for any tag-component in plain text or any translation property variable in **./EBINeutrinoROOT/resources/language** folder.  


_Codecontrol_

The codecontrol xml tag specify the script file to be bind within this GUI View.
 
 `<codecontrol name="groovy" path="csvExport/activityCSV.groovy"/>`

The name describe the engine to be used to parse the script, the location where the codecontrol will search for script, is specified with the path property. 
