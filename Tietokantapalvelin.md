# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBserver1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria. 

Asennushakemisto: C:\Program Files\Microsoft SQL Server\
Instanssi: MSSQLSERVER
Järjestelmätietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Tavalliset tietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup



Analysis service
Datahakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Lokihakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Väliaikaishakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asennuksen initiaalitiedosto: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112533\ConfigurationFile.ini

Täydelinnen konfiguraatio löytyy [Tästä](https://github.com/pajunenemil/kyberturva1/blob/1ef978e541a25d2970cfe0a06afa6799092d8ff5/Sqlserverconfiguration.txt)

## SQL Server -palvelutilit
Tietokantapalvelimen keskitettyä hallintaa varten luotiin sueraavat tunnukset:

| Name	| Type	| Description |	
|---|---|---|
DBagent	| User	| Hallinta-agentti	
DBAnalysis	|User | SQL analysis services
DBIntegration |	User	| SQL integration services	
DBserver |	User	| SQL server database services	

Kaikkien palvelutunnusten salasana on 'Q2werty'.

Palvelutunnukset voidaan luoda käyttämällä [tätä](https://github.com/pajunenemil/kyberturva1/blob/ee844e92a8171880985e95158e326c8bebca902c/Palvelutilit.txt)

## Palomuuri 
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö 'SQL Server', joka sallii sisäänulevan liikenteen 'TCP'-porttiin '1433'.

|Name|Group|Profile|Enabled|Action|Override|Program|Local Address|Remote Address|Protocol|Local Port|Remote Port|Authorized Users|Authorized Computers|Authorized Local Principals|Local User Owner|Application Package|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
SQLServer||Domain|Yes|Allow|No|Any|Any|Any|TCP|1433|Any|Any|Any|Any|Any|Any|

Palomuurisäännön asetukset löytyvät [tästä](https://github.com/pajunenemil/kyberturva1/blob/b5ca289343242aac4c2a99262d0b7a81a1399ac7/FirewallRuleSQLserver.txt)

## SQL Server protokollat 
Palvelimella on käytössä  seuraavat protokollat:

Protocol Name|Status
|---|---|
Shared Memory|Enabled
Named Pipes|Enabled
TCP/IP|Enabled

Management Studio ja muut asiakasohjelmat käyttävät seuraavia protokollia:

Name|Order|Enabled
|---|---|---|## 
Shared Memory|1|Enabled
TCP/IP|2|Enabled
Named Pipes|3|Enabled