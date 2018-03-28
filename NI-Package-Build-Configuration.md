Create an NI Package .nipkg file containing your custom device by adding a **package** section to the **build.toml** configuration file. 

You must also include an .nipkg **control file** in the top level of the repository. 

Learn more about the .nipkg control file [here](http://www.ni.com/documentation/en/ni-package-manager/1.0/manual/control-file-attributes/#GUID-16D97F2A-09D6-4F28-A33C-35D1BBEC07A8).  

In the **control** file you should use the *{veristand_version}* and *{nipkg_version}* expressions in the package's **name** and **version** fields.  

These expressions will evaluate to version-specific values during the build process.  
 
For example:  

`Package: switch-custom-device-{veristand_version}`  
`Version: {nipkg_version}`

This is an example package configuration which should be added to the repository's **build.toml** file.

`[package]`  
`type = 'nipkg'`  
`name = 'xyz-custom-device-{veristand_version}'`  
`dev_xml_path = 'Source\Custom Device XYZ.xml'`  
`install_destination = 'documents\National Instruments\NI VeriStand {veristand_version}\Custom Devices' `  

Use the *{veristand_version}* expression in the **build.toml** file in place of the VeriStand year version.  

1. The **type** field should always equal 'nipkg'.
2. The **name** field is used to generate the package name for the custom device. 
3. The **dev_xml_path** field should contain the path to the custom device XML file. This path is relative to the top folder of the repository.
4. The **install_destination** field determines where NI Package Manager will install the package contents. This field should only be changed if a custom device must be installed to another location than the default, e.g. a Timing and Sync Device. 