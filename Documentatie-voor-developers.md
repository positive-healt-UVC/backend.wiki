# Veranderingen/ toevoegingen per release

## Release 0.0.1:
In deze release is het project geïnitialiseerd.
Toevoegingen zijn:
- De twee microservices events en gateway
- Docker wordt gebruikt voor de ontwikkelingsomgeving: dus het bestand   docker-compose.yml is toegevoegd
- Workflows:het bestand  run-test-suites.yml for het uitvoeren van unit-tests bij het pushen. En het bestand deployment.yml met als doel de release te deployen.
- In de microservice events: een database waar de tabel wordt aangemaakt en een index.js bestand met routes om de functies te behandelen en connectie te maken met de frontend via de gateway.
De tabel is gemaakt om de gegevens van de activiteiten te bewaren, zodat activiteiten worden toegevoegd/ aangepast of verwijdert.
Er wordt gebruik gemaakt van sqlite voor de databases.
- De gateway microservice is toegevoegd om de verbinding te maken tussen de microservices en de frontend. De gateway maakt gebruik van axios.
Daarnaast zijn unit-tests toegevoegd om de routes te testen.  De tests staan in gateway/tests/test.js
D e tabel events bevat: Activiteit title, starttijd, eindtijd en locatie.
### Belangrijkste Functies: 
- Activiteiten toevoegen en aanpassen
- De activiteiten latenzien in agenda

Deze release is de eerste en er worden nog meerdere functie toegevoegd in de komende release
Voorbeelden daarvan zijn:
- Groepen toevoegen/ bewerken
- Handicaps en instructie daarover toevoegen
- Groepen koppelen aan activiteiten
- Bepaalde handicaps koppelen aan gebruikers
- Login

 

## Release 1.0.0
In deze Ralease is de applicatie uitgebreid met meerdere functionaliteiten zoals gepland

- Groepen toevoegen/ bewerken
- Handicaps en instructie daarover toevoegen
- Groepen koppelen aan activiteiten
- Bepaalde handicaps koppelen aan gebruikers
- Login
- Deelnemers koppelen aan groepen
Daarvoor zijn de microservices groups, handicaps en login geïmplementeerd.

Belangrijkste Aanpassingen/ toevoegingen per microservice:
### Login:
- Gebruikers kunnen registeren en inloggen
- Gebruikers worden toegevoegd aan de database (tabel “users”)
### Handicaps:
- database: tabel handicaps is toegevoegd om de data van handicaps weer te geven. De tabel bevat gegevens over handicaps en instructie voor begeleiders over het omgaan met zulke handicaps 

### Groups:
- Functies om groepen, toe te voegen en verwijderen
- Database: een tabel met en begeleider groepsnaam is toegevoegd
- index.js bestand met de (add/ put en delete) routes om de functies van groepen te behandelen
### Events:
- Bug fixes: bijvoorbeeld om de juiste datum weer te geven, de activiteiten van de huidige week weer te geven
- Activiteiten verwijderen
- Activiteiten koppelen aan groepen: daarvoor is de tabel “members”. In deze tabel wordt de activiteit gelinkt aan een groep met bepaalde ID.

## Release 1.1.0 Handicaps Dropdown
in deze release is een dropdown in profile om de handicap te selecteren.
Er is een functie toegevoegd die de gegevens van de handicaps tabel ophaalt.
Van deze gegevens wordt de naam van de handicap toegevoegd aan de dropdown.
Bij deze release is de front-end het bestand profile.svelte aangepast.

## Release 1.1.1 Hotfix Refreshing
In deze hot-fix release is een line "Refresh Server" in het bestand github/workflows/docker-image.yml toegevoegd zodat de server refresht.

## Overview exist of all released user stories (and in which release)
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/aliha/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/aliha/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/aliha/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>NL</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Aptos;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:536871559 3 0 0 415 0;}
@font-face
	{font-family:"Segoe UI Emoji";
	panose-1:2 11 5 2 4 2 4 2 2 3;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:3 33554432 0 0 1 0;}
@font-face
	{font-family:"Segoe UI Symbol";
	panose-1:2 11 5 2 4 2 4 2 2 3;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-2147483165 302055407 262144 0 1 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Aptos",sans-serif;
	mso-ascii-font-family:Aptos;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Aptos;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Aptos;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
a:link, span.MsoHyperlink
	{mso-style-priority:99;
	color:#467886;
	text-decoration:underline;
	text-underline:single;}
a:visited, span.MsoHyperlinkFollowed
	{mso-style-noshow:yes;
	mso-style-priority:99;
	color:#96607D;
	mso-themecolor:followedhyperlink;
	text-decoration:underline;
	text-underline:single;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:11.0pt;
	mso-ansi-font-size:11.0pt;
	mso-bidi-font-size:11.0pt;
	font-family:"Aptos",sans-serif;
	mso-ascii-font-family:Aptos;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Aptos;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Aptos;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
.MsoPapDefault
	{mso-style-type:export-only;
	margin-bottom:8.0pt;
	line-height:107%;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 70.85pt 70.85pt 70.85pt;
	mso-header-margin:35.4pt;
	mso-footer-margin:35.4pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Table Normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin-top:0cm;
	mso-para-margin-right:0cm;
	mso-para-margin-bottom:8.0pt;
	mso-para-margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Aptos",sans-serif;
	mso-ascii-font-family:Aptos;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Aptos;
	mso-hansi-theme-font:minor-latin;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
table.MsoTableGrid
	{mso-style-name:"Table Grid";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-priority:39;
	mso-style-unhide:no;
	border:solid windowtext 1.0pt;
	mso-border-alt:solid windowtext .5pt;
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-border-insideh:.5pt solid windowtext;
	mso-border-insidev:.5pt solid windowtext;
	mso-para-margin:0cm;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Aptos",sans-serif;
	mso-ascii-font-family:Aptos;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Aptos;
	mso-hansi-theme-font:minor-latin;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
</style>
<![endif]-->
</head>

<body lang=NL link="#467886" vlink="#96607D" style='tab-interval:35.4pt;
word-wrap:break-word'>
<!--StartFragment-->


Title | URL | Assignees | Status | Priority | Size | Deadline | Release
-- | -- | -- | -- | -- | -- | -- | --
Gateway implementatie | https://github.com/positive-healt-UVC/backend/issues/12 | Ali-A-Hamdan,   djairo27, erjbroek | ✅ Done | 🏔 High | 🐂 Medium | Nov 27, 2023 | 0.1.1
Json   bestand Groups/ Users & Events | https://github.com/positive-healt-UVC/backend/issues/2 | erjbroek,   Lardo-tech, Willem-Arie | ✅ Done | 🏔 High | 🐇 Small | Nov 14, 2023 | 0.1.1
JSON bestand Handicaps | https://github.com/positive-healt-UVC/backend/issues/3 | erjbroek | ✅ Done | 🏔 High | 🐇 Small | Nov 15, 2023 | 0.1.1
Als begeleider wil ik een activiteit kunnen verwijderen   zodat duidelijk is voor de gebruikers dat de activiteit niet meer door gaat | https://github.com/positive-healt-UVC/backend/issues/34 | Ali-A-Hamdan | ✅ Done | 🏔 High | 🦑 Large | Dec 13, 2023 | 0.1.1
Als begeleider wil ik een activiteit kunnen aanmaken zodat   gebruikers hieraan mee kunnen doen | https://github.com/positive-healt-UVC/backend/issues/35 | erjbroek | ✅ Done | 🏔 High | 🐂 Medium | Dec 13, 2023 | 0.1.1
Als begeleider wil ik een datum kunnen uitkiezen voor een   activiteit zodat de gebruikers weten wanneer ze bij de activiteit moeten zijn | https://github.com/positive-healt-UVC/backend/issues/36 | erjbroek | ✅ Done | 🏔 High | 🐂 Medium | Dec 13, 2023 | 0.1.1
Als begeleider wil ik een datum kunnen aanpassen voor een   activiteit zodat iedereen die meedoet met de activiteit weet dat het op een   ander moment plaats zal vinden | https://github.com/positive-healt-UVC/backend/issues/37 | Ali-A-Hamdan | ✅ Done | 🏔 High | 🐂 Medium | Dec 13, 2023 | 0.1.1
Als gebruiker wil ik informatie van de activiteit kunnen   zien zodat ik weet hoe ik me erop kan voorbereiden | https://github.com/positive-healt-UVC/backend/issues/4 | erjbroek, Lardo-tech | ✅ Done |   | 🐂 Medium | Jan 17, 2024 | 0.1.1
Als begeleider wil ik graag een homepagina waarmee ik door   de pagina’s van de applicatie heen kan navigeren zodat ik snel kan vinden   waar ik naar opzoek ben | https://github.com/positive-healt-UVC/backend/issues/57 | ItsDimitrie | ✅ Done |   |   | Jan 17, 2024 | 0.1.1
Als gebruiker wil ik de agenda willen zien met   activiteiten zodat ik weet waar en wanneer ik ergens moet zijn | https://github.com/positive-healt-UVC/backend/issues/6 | erjbroek, Lardo-tech | ✅ Done |   | 🐂 Medium | Nov 15, 2023 | 0.1.1
Als begeleider wil ik een locatie kunnen aanpassen zodat   iedereen die meedoet met de activiteit weet dat de activiteit ergens anders   plaatsvindt | https://github.com/positive-healt-UVC/backend/issues/64 |   | ✅ Done |   |   | Jan 17, 2024 | 0.1.1
Als gebruiker wil ik de startijd kunnen zien van mijn   activiteit in de agenda zodat ik weet hoe laat ik bij de activiteit moet zijn | https://github.com/positive-healt-UVC/backend/issues/7 | erjbroek, Lardo-tech | ✅ Done |   | 🐂 Medium | Nov 15, 2023 | 0.1.1
Als gebruiker wil ik de eindtijd kunnen zien van mijn   activiteit in de agenda zodat ik weet tot hoe laat ik bezig ben | https://github.com/positive-healt-UVC/backend/issues/8 | erjbroek, Lardo-tech | ✅ Done |   | 🐂 Medium | Nov 15, 2023 | 0.1.1
Backend server moet opgestart kunnen worden met Docker   compose up | https://github.com/positive-healt-UVC/backend/issues/9 | djairo27, ItsDimitrie, Jimmaphy | ✅ Done | 🌋 Urgent | 🐂 Medium | Nov 20, 2023 | 0.1.1
Als gebruiker wil ik een homepagina hebben waarmee ik kan   navigeren naar andere pagina’s zodat ik snel kan vinden waar ik naar op zoek   ben. | https://github.com/positive-healt-UVC/frontend/issues/10 | djairo27, ItsDimitrie | ✅ Done | 🏔 High | 🐂 Medium | Nov 24, 2023 | 0.1.1
Als begeleider wil ik de starttijd kunnen aanpassen van   een activiteit in de agenda zodat ik eerder of later kan beginnen met een   activiteit | https://github.com/positive-healt-UVC/frontend/issues/28 | erjbroek, Lardo-tech | ✅ Done |   |   | Jan 17, 2024 | 0.1.1
Als begeleider wil ik de eindtijd kunnen aanpassen van een   activiteit in de agenda zodat ik langer door kan gaan met een activiteit waar   nodig | https://github.com/positive-healt-UVC/frontend/issues/29 | erjbroek, Lardo-tech | ✅ Done |   |   | Nov 20, 2023 | 0.1.1
Als begeleider wil ik een titel kunnen aanpassen van de   activiteit zodat ik de activiteit eventueel kan aanpassen | https://github.com/positive-healt-UVC/frontend/issues/30 | Ali-A-Hamdan | ✅ Done |   | 🐂 Medium | Nov 20, 2023 | 0.1.1
Als begeleider wil ik de beschrijving van een activiteit   kunnen toevoegen zodat de gebruikers weten waar de activiteiten over gaan | https://github.com/positive-healt-UVC/frontend/issues/38 | Ali-A-Hamdan | ✅ Done | 🏕 Medium | 🐂 Medium | Dec 13, 2023 | 0.1.1
Komende activiteiten toevoegen aan de homepage | https://github.com/positive-healt-UVC/frontend/issues/58 | Ali-A-Hamdan | ✅ Done |   | 🐂 Medium | Nov 29, 2023 | 0.1.1
Als begeleider wil ik de eindtijd kunnen zien van een   activiteit in de agenda zodat ik weet tot hoe laat ik bezig ben met de   gebruikers | https://github.com/positive-healt-UVC/frontend/issues/71 | erjbroek, ItsDimitrie, Lardo-tech | ✅ Done | 🏕 Medium | 🐇 Small | Dec 13, 2023 | 0.1.1
Als begeleider wil ik een locatie kunnen toevoegen aan de   activiteit zodat de gebruikers weten waar ze moeten zijn | erjbroek | ✅ Done | 🏕 Medium | 🐇 Small |   | 0.1.1
Dynamic gateway | https://github.com/positive-healt-UVC/backend/issues/11 | djairo27 | ✅ Done | 🏔 High | 🐂 Medium | Nov 27, 2023 | 1.0.0
Als gebruiker wil ik in kunnen loggen, zodat ik een   geautoriseerde sessie heb waarin ik mijn eigen gegevens/activiteiten kan zien | https://github.com/positive-healt-UVC/backend/issues/17 | djairo27, Willem-Arie | ✅ Done | 🏕 Medium | 🦑 Large | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik graag kunnen inloggen zodat ik   toegang heb tot mijn eigen specifieke account. | https://github.com/positive-healt-UVC/backend/issues/48 | djairo27, Willem-Arie | ✅ Done | 🏕 Medium | 🐂 Medium | Nov 20, 2023 | 1.0.0
Als begeleider wil ik graag mijn profiel kunnen aanpassen   zodat ik mijn persoonlijke informatie kan bijwerken/veranderen | https://github.com/positive-healt-UVC/backend/issues/49 | djairo27 | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik graag mij zelf kunnen registreren   zodat ik mijn eigen account met eigen gegevens bij kan houden. | https://github.com/positive-healt-UVC/backend/issues/5 | djairo27, Willem-Arie | ✅ Done |   | 🐂 Medium | Nov 20, 2023 | 1.0.0
Als begeleider wil ik graag mij zelf kunnen registreren   zodat ik mijn eigen account met eigen gegevens kan bijhouden | https://github.com/positive-healt-UVC/backend/issues/50 | djairo27, Willem-Arie | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als begeleider wil ik graag kunnen inloggen zodat ik   toegang heb tot mijn eigen specifieke account | https://github.com/positive-healt-UVC/backend/issues/55 | djairo27, Willem-Arie | ✅ Done |   |   | Dec 20, 2023 | 1.0.0
Als begeleider wil ik groepen kunnen bewerken/aanpassen   zodat ik eventueel mensen in/uit groepen kan zetten | https://github.com/positive-healt-UVC/backend/issues/56 |   | ✅ Done | 🏔 High | 🦑 Large | Jan 17, 2024 | 1.0.0
Als begeleider wil ik groepen kunnen aanmaken zodat ik   makkelijk meerdere mensen die bij elkaar horen kan toevoegen aan een   activiteit | https://github.com/positive-healt-UVC/backend/issues/58 | Ali-A-Hamdan | ✅ Done | 🏕 Medium | 🐂 Medium | Jan 17, 2024 | 1.0.0
Als begeleider wil ik kunnen zien welke groepen er bij   welke activiteit horen zodat ik snel kan zien welke personen bij deze   activiteit komen opdagen | https://github.com/positive-healt-UVC/backend/issues/59 | Ali-A-Hamdan | ✅ Done | 🏕 Medium | 🐂 Medium | Jan 17, 2024 | 1.0.0
Als begeleider wil ik mensen kunnen verwijderen uit een   groep zodat mensen die niet meer in de groep zitten, geen meldingen meer   krijgen over activiteiten | https://github.com/positive-healt-UVC/backend/issues/60 | Ali-A-Hamdan | ✅ Done | 🏕 Medium | 🐂 Medium | Jan 17, 2024 | 1.0.0
Als begeleider wil ik graag groepen kunnen koppelen aan   activiteiten zodat de mensen in de groepen weten welke activiteiten ze hebben | https://github.com/positive-healt-UVC/backend/issues/61 | Ali-A-Hamdan, erjbroek | ✅ Done | 🏕 Medium | 🐂 Medium | Jan 17, 2024 | 1.0.0
Als begeleider wil ik de gekoppelde groep kunnen zien in   de agenda zodat ik weet met welke mensen ik de activiteit ga doen | https://github.com/positive-healt-UVC/backend/issues/62 | Ali-A-Hamdan | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik aan kunnen geven wat mijn handicaps   zijn zodat hier rekening mee gehouden kan worden bij de activiteiten | https://github.com/positive-healt-UVC/backend/issues/63 | Ali-A-Hamdan | ✅ Done |   |   | Jan 17, 2024 | 1.1.0
Als begeleider wil ik graag de beperkingen van de   gebruiker kunnen opvragen zodat ik weet dat de gebruikers wel en niet kunnen | https://github.com/positive-healt-UVC/backend/issues/67 | Ali-A-Hamdan | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als begeleider wil ik graag kunnen zien wanneer een foto   klaar is met inladen zodat ik weet hoe lang de foto nog nodig heeft om te   laden | https://github.com/positive-healt-UVC/frontend/issues/100 |   | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik graag mijn profiel kunnen aanpassen   zodat ik de gegevens goed kan zetten in het geval dat deze niet kloppen | https://github.com/positive-healt-UVC/frontend/issues/105 | djairo27 | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als begeleider wil ik graag kunnen zien wie er in welke   groep zit zodat ik weet met wat voor soort mensen ik moet werken tijdens een   activiteit | https://github.com/positive-healt-UVC/frontend/issues/106 | Ali-A-Hamdan | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik alle deelnemers kunnen bekijken van   een activiteit zodat ik snel kan zien wie er wel en niet zijn komen opdagen | https://github.com/positive-healt-UVC/frontend/issues/107 | Ali-A-Hamdan | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als begeleider wil ik graag de risico factoren van de   gebruiker kunnen opvragen zodat ik weet waar ik rekening mee moet houden | https://github.com/positive-healt-UVC/frontend/issues/109 | Ali-A-Hamdan, Jimmaphy | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als begeleider wil ik graag de omgangsvormen van de   gebruiker kunnen opvragen zodat ik weet waar ik rekening mee moet houden   tijdens het uitvoeren van de activiteit | https://github.com/positive-healt-UVC/frontend/issues/110 | Ali-A-Hamdan, Jimmaphy | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik informatie over mijn beperkingen   kunnen delen zodat de begeleider weet wat ik wel en niet kan | https://github.com/positive-healt-UVC/frontend/issues/111 | Ali-A-Hamdan | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik goed op de hoogte worden gesteld van   een specifieke 500 error pagina. | https://github.com/positive-healt-UVC/frontend/issues/12 | ItsDimitrie | ✅ Done |   |   | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik dat ik goed op de hoogte word gesteld   van een specifieke 404 error pagina. | https://github.com/positive-healt-UVC/frontend/issues/13 | ItsDimitrie | ✅ Done | 🏝 Low | 🐇 Small | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik altijd snel terug kunnen navigeren   naar de homepagina door een knop zodat ik snel en makkelijk door de   applicatie heen kan navigeren | https://github.com/positive-healt-UVC/frontend/issues/15 | djairo27, ItsDimitrie | ✅ Done | 🏝 Low | 🦔 Tiny | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik een instellingen pagina hebben waar   in ik algemenen instellingen kan wijzigen. | https://github.com/positive-healt-UVC/frontend/issues/16 | ItsDimitrie | ✅ Done | 🏕 Medium | 🦑 Large | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik graag mijn profiel kunnen bekijken   zodat ik mijn eigen informatie kan zien en controleren | https://github.com/positive-healt-UVC/frontend/issues/17 | djairo27, Willem-Arie | ✅ Done | 🏕 Medium | 🐂 Medium | Nov 20, 2023 | 1.0.0
Als begeleider wil ik graag mijn profiel willen bekijken   zodat ik weet wat voor persoonlijke informatie er allemaal gekoppeld is | https://github.com/positive-healt-UVC/frontend/issues/18 | djairo27, Willem-Arie | ✅ Done | 🏕 Medium | 🐂 Medium | Nov 20, 2023 | 1.0.0
Docker compose bestand toevoegen aan de frontend van de   applicatie | https://github.com/positive-healt-UVC/frontend/issues/19 | Willem-Arie | ✅ Done | 🌋 Urgent | 🦔 Tiny | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik de locatie kunnen zien van mijn   activiteit in de agenda zodat ik weet waar ik moet zijn | https://github.com/positive-healt-UVC/frontend/issues/22 | erjbroek, Lardo-tech | ✅ Done |   |   | Nov 20, 2023 | 1.0.0
Als begeleider wil ik graag een knop hebben waarmee ik   altijd terug kan naar de homepagina zodat ik snel en makkelijk door de   applicatie heen kan navigeren | https://github.com/positive-healt-UVC/frontend/issues/23 | djairo27, ItsDimitrie | ✅ Done | 🏔 High | 🦔 Tiny | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik de beschrijving kunnen zien van mijn   activiteit in de agenda zodat ik meer te weten krijg over de activiteit | https://github.com/positive-healt-UVC/frontend/issues/24 | erjbroek, Lardo-tech | ✅ Done | 🏔 High | 🐂 Medium | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik een knop waarmee ik naar de vorige   pagina wordt geleid zodat ik snel en gemakkelijk door de applicatie heen kan   navigeren | https://github.com/positive-healt-UVC/frontend/issues/25 | ItsDimitrie | ✅ Done | 🏕 Medium | 🦔 Tiny | Nov 20, 2023 | 1.0.0
Als begeleider wil ik de naam van de activiteit kunnen   zien in de agenda zodat ik weet welke activiteit er is | https://github.com/positive-healt-UVC/frontend/issues/27 | erjbroek, Lardo-tech | ✅ Done | 🏕 Medium | 🐂 Medium | Nov 20, 2023 | 1.0.0
Als begeleider wil ik een titel kunnen toevoegen aan de   activiteit zodat er een duidelijke naam is wat de activiteit omschrijft | https://github.com/positive-healt-UVC/frontend/issues/39 | erjbroek, Lardo-tech | ✅ Done | 🏕 Medium | 🐂 Medium | Nov 20, 2023 | 1.0.0
Als gebruiker wil ik een overzichtelijke pagina hebben om   de applicatie te verbinden met de NFC horloge | https://github.com/positive-healt-UVC/frontend/issues/42 | ItsDimitrie | ✅ Done | 🏕 Medium | 🐂 Medium | Nov 22, 2023 | 1.0.0
Als gebruiker wil ik verder kunnen kijken naar toekomstige   activiteiten in de agenda zodat ik weet wat voor activiteiten er allemaal   aankomen | https://github.com/positive-healt-UVC/frontend/issues/59 | Ali-A-Hamdan, erjbroek | ✅ Done |   | 🐂 Medium | Nov 29, 2023 | 1.0.0
Als gebruiker wil ik graag kunnen zien welke activiteiten   ik al heb gedaan in de agenda zodat ik kan zien wat er nog moet gebeuren en   hoeveel ik gedaan heb | https://github.com/positive-healt-UVC/frontend/issues/72 | erjbroek, Lardo-tech | ✅ Done | 🏕 Medium | 🦑 Large | Dec 13, 2023 | 1.0.0
Als begeleider wil ik de starttijd kunnen zien van een   activiteit in de agenda zodat ik weet hoe laat ik moet beginnen met   voorbereiden | https://github.com/positive-healt-UVC/frontend/issues/73 | erjbroek, Lardo-tech | ✅ Done | 🏔 High | 🐂 Medium | Dec 13, 2023 | 1.0.0
Als begeleider wil ik graag een knop hebben waarmee ik   terug kan gaan naar de vorige pagina zodat ik snel en makkelijk door de   applicatie heen kan navigeren | https://github.com/positive-healt-UVC/frontend/issues/74 | ItsDimitrie | ✅ Done | 🏔 High | 🦔 Tiny | Dec 13, 2023 | 1.0.0
Als begeleider wil ik de beschrijving van een activiteit   kunnen aanpassen zodat de gebruikers beter weten wat ze moeten doen | https://github.com/positive-healt-UVC/frontend/issues/80 | Ali-A-Hamdan | ✅ Done |   |   | Dec 13, 2023 | 1.0.0
Als begeleider wil ik mensen kunnen toevoegen aan een   groep zodat ik bij kan houden wie welke activiteit doet | https://github.com/positive-healt-UVC/frontend/issues/92 |   | ✅ Done | 🏕 Medium | 🐂 Medium | Jan 18, 2024 | 1.0.0
Als begeleider wil ik graag groepen kunnen verwijderen van   een activiteit zodat ze niet per ongeluk vast zijn gekoppeld aan een   activiteit bij het kiezen van de verkeerde groep | https://github.com/positive-healt-UVC/frontend/issues/94 |   | ✅ Done |   |   | Jan 18, 2024 | 1.0.0
Als begeleider wil ik meer informatie kunnen opvragen van   een gebruiker in een specifieke groep zodat ik extra informatie over hen heb   die handig zijn bij een specifieke activiteit | https://github.com/positive-healt-UVC/frontend/issues/95 |   | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als begeleider wil ik een activiteit kunnen aanpassen   zodat we een betere activiteit kunnen pakken voor bepaalde beperkingen | https://github.com/positive-healt-UVC/frontend/issues/96 |   | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik graag mijn activiteiten kunnen zien   per week zodat ik alvast kan inplannen op welke dag ik wanneer druk ben | https://github.com/positive-healt-UVC/frontend/issues/98 | erjbroek | ✅ Done |   |   | Jan 17, 2024 | 1.0.0
Als gebruiker wil ik graag kunnen uitloggen zodat andere   niet op mijn account kunnen wanneer ik er niet ben | https://github.com/positive-healt-UVC/frontend/issues/99 | djairo27, Willem-Arie | ✅ Done |   |   | Jan 17, 2024 | 1.0.0



<!--EndFragment-->
</body>

</html>

Behaalde leerdoelen (van Learning outcome 4): 
- 1.2 every release is based on well formatted user stories
- 2.2 an overview exist of all released user stories (and in which release)
- 2.7 project documentation is updated for every release (to support onboarding a new developer/tester)