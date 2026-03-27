# Faminsimolator-Website-Hilfe-
Auf meiner Seite kann man die saatzeitpunkte und die ernte zeitpunkte einsehen 

<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<title>LS25 Fruchtsorten, Fahrzeuge</title>
<style>
    body { font-family: Arial; background: #f4f4f4; }
    table {
        border-collapse: collapse;
        width: 90%;
        margin: 20px auto;
        background: white;
    }
    th, td {
        border: 1px solid #333;
        padding: 10px;
        text-align: center;
    }

    th.fruit {
        background: green;
        color: white;
    }
    th.cars {
        background: red;
        color: white;
    }

    .lkw {
        display: default;
    }
    .pkw {
        display: default;
    }
    .anh {
        display: default;
    }
    .traktor {
        display: default;
    }
    .other {
        display: default;
    }
    .fes {
        display: default;
    }
    .schneid {
        display: default;
    }
    .haechler {
        display: default;
    }
    .dresch {
        display: default;
    }
    .ladewagen {
        display: default;
    }
    .mtech {
        display: default;
    }
    .schwad {
        display: default;
    }
    .sähtech {
        display: default;
    }
    .schneidwag {
        display: default;
    }
    .wender {
        display: default;
    }
    .pflug {
        display: default;
    }






</style>
<script type="text/javascript">
    function filterType (p_type) {
        console.log ("function filterType (" + p_type + ")" );
        let rows = document.getElementsByClassName ("cars");
        console.log ("rows = " + rows.length);
        for (let i = 0; i<rows.length; i++) {
            console.log (i + ": " + rows[i].classList+" "+rows[i].nodeName+" "+rows[i].tagName);
            if (rows[i].nodeName=="TR"){
                if (p_type!="alle" && !rows[i].classList.contains(p_type)) {
                    rows[i].style.display = "none";
                } else {
                    rows[i].style.display = "table-row";
                }
            }
        }
        return false;
    }
</script>
</head>
<body>

<h2 style="text-align:center;">Fruchtsorten in LS25 mit Zeiten</h2>

<table>
<tr>
    <th class="fruit">Frucht</th>
    <th class="fruit">Kategorie</th>
    <th class="fruit">Saatzeit</th>
    <th class="fruit">Erntezeit</th>
</tr>

<tr><td>Weizen</td><td>Getreide</td><td>Sep - Okt</td><td>Jul</td></tr>
<tr><td>Gerste</td><td>Getreide</td><td>Sep - Okt</td><td>Jun - Jul</td></tr>
<tr><td>Hafer</td><td>Getreide</td><td>Mär - Apr</td><td>Aug</td></tr>
<tr><td>Raps</td><td>Ölpflanze</td><td>Aug</td><td>Jul</td></tr>
<tr><td>Sorghum</td><td>Getreide</td><td>Apr - Mai</td><td>Sep - Okt</td></tr>

<tr><td>Mais</td><td>Standard</td><td>Apr - Mai</td><td>Sep - Okt</td></tr>
<tr><td>Sonnenblumen</td><td>Ölpflanze</td><td>Mär - Apr</td><td>Sep - Okt</td></tr>
<tr><td>Sojabohnen</td><td>Hülsenfrucht</td><td>Apr - Mai</td><td>Okt</td></tr>

<tr><td>Kartoffeln</td><td>Wurzelfrucht</td><td>Apr</td><td>Sep</td></tr>
<tr><td>Zuckerrüben</td><td>Wurzelfrucht</td><td>Mär - Apr</td><td>Okt - Nov</td></tr>
<tr><td>Zuckerrohr</td><td>Spezial</td><td>Mär - Apr</td><td>Okt - Nov</td></tr>

<tr><td>Baumwolle</td><td>Textil</td><td>Apr</td><td>Okt</td></tr>
<tr><td>Trauben</td><td>Plantage</td><td>—</td><td>Sep - Okt</td></tr>
<tr><td>Oliven</td><td>Plantage</td><td>—</td><td>Sep - Okt</td></tr>

<tr><td>Pappel</td><td>Forst</td><td>Ganzjährig</td><td>Ganzjährig</td></tr>
<tr><td>Gras</td><td>Futter</td><td>Mär - Okt</td><td>Mehrfach</td></tr>
<tr><td>Sommerweizen</td><td>Getreide</td><td>Mär - Apr</td><td>Jul - Aug</td></tr>
<tr><td>Sommergerste</td><td>Getreide</td><td>Mär - Apr</td><td>Jul - Aug</td></tr>
</table>


<h2 style="text-align:center;">Fahrzeuge im Besitz</h2>

<a href="javascript:filterType('pkw')">alle PKW</a> <a href="javascript:filterType('lkw')">alle LKW</a> <a href="javascript:filterType('traktor');">alle Traktor</a><br />
<a href="javascript:filterType('alle')">Zurücksetzen</a> <a href="javascript:filterType('anh')">alle Anhänger</a> <a href="javascript:filterType('dresch')">alle Drescher</a>
<a href="javascript:filterType('pflug')">alle Pflüge</a> <a href="javascript:filterType('other')">alle anderren</a> <a href="javascript:filterType('ladewagen')">alle Ladewagen</a>
<a href="javascript:filterType('mtech')">alle Mehtechnik</a> <a href="javascript:filterType('haeckler')">alle Häckler</a>
<table>
<tr>
    
<th class="cars">Fahrzeuge</th>  
<th class="cars">Fahrzeugart</th>

</tr>          
    <tr class="cars fes"><td>AGRIFAC Condor Endurance II</td><td>----</td></tr>
    <tr class="cars other"><td>AlbuttSilagegabel</td><td>----</td></tr>
    <tr class="cars pkw"><td>Audi RS6 Avant GT</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars anh"><td>Brantner DD24073/2 XXL</td><td>----</td></tr>
    <tr class="cars traktor"><td>Claas Axion 960</td><td>----</td></tr>
    <tr class="cars schneid"><td>Claas Convio Flex 13,8m</td><td>----</td></tr>
    <tr class="cars schneid"><td>Claas Convio Flex 13,8m</td><td>----</td></tr>
    <tr class="cars schneid"><td>Claas Convio Flex 13,8m</td><td>----</td></tr>
    <tr class="cars haeckler"><td>Claas Jaguar Terra Trac</td><td>----</td></tr>
    <tr class="cars haeckler"><td>Claas Jaguar Terra Trac</td><td>----</td></tr>
    <tr class="cars dresch"><td>Claas Lexion 8800</td><td>----</td></tr>
    <tr class="cars dresch"><td>Claas Lexion 8800</td><td>----</td></tr>
    <tr class="cars dresch"><td>Claas Lexion 8800</td><td>----</td></tr>
    <tr class="cars schneid"><td>Claas Orbis 900</td><td>----</td></tr>
    <tr class="cars schneid"><td>Claas Orbis 900</td><td>----</td></tr>
    <tr class="cars traktor"><td>Claas Xerion 5000 Annivaersary</td><td>----</td></tr>
    <tr class="cars traktor"><td>Deutz-Fahr 82283 TTV</td><td>----</td></tr>
    <tr class="cars other"><td>Dalbo Mega Roll 2430</td><td>----</td></tr>
    <tr class="cars anh"><td>Farmtech Dpw 1800 Autoload</td><td>----</td></tr>
    <tr class="cars traktor"><td>Fendt Vario 1050</td><td>----</td></tr>
    <tr class="cars traktor"><td>Fendt Vario 1050 Gen 2</td><td>----</td></tr>
    <tr class="cars traktor"><td>Fendt Vario 1050 Gen 2</td><td>----</td></tr>
    <tr class="cars ladewagen"><td>Fendt Tigo 100 XR D</td><td>----</td></tr>
    <tr class="cars ladewagen"><td>Fendt Tigo 100 XR D</td><td>----</td></tr>
    <tr class="cars mtech"><td>Krone Big M 450</td><td>----</td></tr>
    <tr class="cars mtech"><td>Krone Big M 450</td><td>----</td></tr>
    <tr class="cars schwad"><td>Krone Swadro TC 1370</td><td>----</td></tr>
    <tr class="cars sähtech"><td>Kuhn Expro 6000 RC</td><td>----</td></tr>
    <tr class="cars sähtech"><td>Kuhn Expro 6000 RC</td><td>----</td></tr>
    <tr class="cars traktor"><td>Kuhn SPW Interse</td><td>----</td></tr>
    <tr class="cars traktor"><td>Kotte Ptr 30.000</td><td>----</td></tr>
    <tr class="cars traktor"><td>Lizard MKS 32</td><td>----</td></tr>
    <tr class="cars traktor"><td>Lizard MKS 32</td><td>----</td></tr>
    <tr class="cars traktor"><td>Lizard TankTrailer25</td><td>----</td></tr>
    <tr class="cars lkw"><td>MAN TGS TG3 480</td><td>----</td></tr>
    <tr class="cars lkw"><td>MAN TGS TG3 480</td><td>----</td></tr>
    <tr class="cars lkw"><td>MAN TGS TG3 480</td><td>----</td></tr>
    <tr class="cars lkw"><td>MAN TGS TG3 480</td><td>----</td></tr>
    <tr class="cars traktor"><td>Meprozet Cistern 30.000l</td><td>----</td></tr>
    <tr class="cars traktor"><td>Meprozet Cistern 30.000l</td><td>----</td></tr>
    <tr class="cars traktor"><td>Merdedes-Benz Truckes MB-trac 1800 intercooler</td><td>----</td></tr>
    <tr class="cars schneidwag"><td>Nardi N60-45</td><td>----</td></tr>
    <tr class="cars schneidwag"><td>Nardi N60-45</td><td>----</td></tr>
    <tr class="cars schneidwag"><td>Nardi N60-45</td><td>----</td></tr>
    <tr class="cars wender"><td>Pöttinger HIT 16.18 T</td><td>----</td></tr>
    <tr class="cars pflug"><td>Pöttinger Servo T 6000 P</td><td>----</td></tr>
    <tr class="cars traktor"><td>Stery Absolut 6280 T 6000 P</td><td>----</td></tr>
    <tr class="cars traktor"><td>Samson Agro US 235 Dynamic</td><td>----</td></tr>
    <tr class="cars other"><td>Volvo Hochkippschaufel</td><td>----</td></tr>
    <tr class="cars traktor"><td>Volvo L180H</td><td>----</td></tr>
    <tr class="cars pflug"><td>Väderstad NZ Extreme 1425</td><td>----</td></tr>
</table>

</body>
</html>


