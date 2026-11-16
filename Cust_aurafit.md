# How-To: Install custom variations of Aura:fit software

1. Get and install Unitron [TrueFit](https://www.unitron.com/global/en_us/professionals/truefit.html)
2. Make sure you close TrueFit completely (check system tray too!)
3. Backup `C:\Program Files (x86)\Unitron\Unitron TrueFit\config\app.xml` file just in case
4. Open `C:\Program Files (x86)\Unitron\Unitron TrueFit\config\app.xml` file with your preferred XML/Text editor (Microsoft's Notepad will do if you don't want to install anything else. Microsoft's [XML Notepad](https://microsoft.github.io/XmlNotepad/) is free too and highly recommended.)
5. Locate `appDistributor` attribute in the `appSettings` tag (XPath: `/configuration/appSettings/@appDistributor`) which should have default value `Unitron`; a screenshot with XML Notepad for example:<br><img width="746" height="617" alt="image" src="https://github.com/user-attachments/assets/150693e0-d77f-4169-9e69-b916a8362d5d" />
6. Modify its value as needed (see table below) and save, that's it:

|Value of `appDistributor`|Variation|
|-------------------------|---------|
|Unitron|Unitron TrueFit|
|AudioNova|Aura:fit AudioNova|
|UnitronGenericPL|Vista Aura:fit|
|UHCH|Aura:fit Relate|
|SpecSaver|Specsavers Advance|
|Balance|Hansaton|
