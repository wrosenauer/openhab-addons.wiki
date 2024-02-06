<p><strong>openHAB Connected Car Binding for Audi, VW, Skoda and SEAT</strong></p>
<p>This binding integrates various connected car services into openHAB 
and supports different brands. The binding provides a bunch of status 
data (like milage, maintenance data, error indicators etc.), geo data 
for car position as well as some control functions.  Depending on brand 
and car model available information and actions differ.</p>
<p></p><div class="lightbox-wrapper"><a class="lightbox" href="https://community-openhab-org.s3.dualstack.eu-central-1.amazonaws.com/original/3X/4/e/4e8a2e563d75d563d5d6287611235d0a37785989.png" data-download-href="/uploads/short-url/bcNieDhYSgy2BjRfuQ0OtweaLsR.png?dl=1" title="119629166-0c4b1980-be0e-11eb-83dc-14660c0f3448" rel="noopener nofollow ugc"><img src="https://community-openhab-org.s3.dualstack.eu-central-1.amazonaws.com/optimized/3X/4/e/4e8a2e563d75d563d5d6287611235d0a37785989_2_497x500.png" alt="119629166-0c4b1980-be0e-11eb-83dc-14660c0f3448" data-base62-sha1="bcNieDhYSgy2BjRfuQ0OtweaLsR" width="497" height="500" srcset="//community-openhab-org.s3.dualstack.eu-central-1.amazonaws.com/optimized/3X/4/e/4e8a2e563d75d563d5d6287611235d0a37785989_2_497x500.png, //community-openhab-org.s3.dualstack.eu-central-1.amazonaws.com/original/3X/4/e/4e8a2e563d75d563d5d6287611235d0a37785989.png 1.5x, //community-openhab-org.s3.dualstack.eu-central-1.amazonaws.com/original/3X/4/e/4e8a2e563d75d563d5d6287611235d0a37785989.png 2x" data-small-upload="//community-openhab-org.s3.dualstack.eu-central-1.amazonaws.com/optimized/3X/4/e/4e8a2e563d75d563d5d6287611235d0a37785989_2_10x10.png" style="aspect-ratio: 497 / 500;" loading="lazy"><div class="meta">
<svg class="fa d-icon d-icon-far-image svg-icon" aria-hidden="true"><use href="https://community.openhab.org/t/connectedcar-binding-myaudi-volkswagen-vw-id-skoda-enyaq-seat-ford-wecharge/92378#far-image"></use></svg><span class="filename">119629166-0c4b1980-be0e-11eb-83dc-14660c0f3448</span><span class="informations">669×673 80.5 KB</span><svg class="fa d-icon d-icon-discourse-expand svg-icon" aria-hidden="true"><use href="https://community.openhab.org/t/connectedcar-binding-myaudi-volkswagen-vw-id-skoda-enyaq-seat-ford-wecharge/92378#discourse-expand"></use></svg>
</div></a></div><p></p>
<p>The binding has specific support per brand, this gets implemented step-by-step. Current Status::</p>
<ul>
<li>Audi - myAudi service is supported for EU, not for US (I’m open to do this, but needs a tester)</li>
<li>Volkswagen: implemented &amp; verified  (CarNet)</li>
<li>Skoda - Skoda Connect implemented &amp; verified (CarNet)</li>
<li>Skoda Enyaq: implemented &amp; verified (Skoda Native API)</li>
<li>Seat: Implemented, but untested (so far no tester)</li>
<li>VW ID:  implemented &amp; verified (WeConnect ID.)</li>
<li>Ford: implemented &amp; verified</li>
<li>ID.Charger Connect &amp; Pro: implemented &amp; verified</li>
</ul>
<p>What’s next? (looking for contributors/testers)</p>
<ul>
<li>Fiat: discussable</li>
<li>Elli Wallbox</li>
<li>Skoda Powerpass: looking for testers</li>
</ul>
<div class="md-table">

Thing | Description | Portal | API
-- | -- | -- | --
myaudi | myAudi Account thing (bridge) | https://myaudi.de 151 | CarNet
volkswagen | myVolkswagen Account  (bridge) | https://myvolkswagen.de 128 | CarNet
skoda | Skoda Connect Account (bridge) | https://www.skoda-connect.com 84 | CarNet
seat | myVolkswagen Account (bridge) | myVolkswagen │Anmelden & Volkswagen ID │ Volkswagen Deutschland 44 | CarNet
vwid | VW ID. Account (bridge) | https://myvolkswagen.de 128 | WeConnect.ID
skoda-e | Skoda Enyaq Account (bridge) | https://www.skoda-connect.com 84 | Skoda Native + CarNet
ford | FordPass Account (bridge) | https://fordpass.com 49 | FordPass
wecharge | VW ID.Charger Account (bridge) | https://web-home-mobile.apps.emea.vwapps.io/ 35 | WeCharge


</div><p>WinH = Window Heat, HF=Honk and Flash; GeoA = Geo Alerts|SpedA = Speed Alerts<br>
blank=unknown/untested, yes=feature available and verified, no=feature 
available, but not supported/doesn’t work; n/a=feature not available</p>
<hr>openHAB Connected Car Binding for Audi, VW, Skoda and SEAT

This binding integrates various connected car services into openHAB and supports different brands. The binding provides a bunch of status data (like milage, maintenance data, error indicators etc.), geo data for car position as well as some control functions. Depending on brand and car model available information and actions differ.

119629166-0c4b1980-be0e-11eb-83dc-14660c0f3448
119629166-0c4b1980-be0e-11eb-83dc-14660c0f3448669×673 80.5 KB

The binding has specific support per brand, this gets implemented step-by-step. Current Status::

    Audi - myAudi service is supported for EU, not for US (I’m open to do this, but needs a tester)
    Volkswagen: implemented & verified (CarNet)
    Sokda - Skoda Connect implemented & verified (CarNet)
    Skoda Enyaq: implemented & verified (Skoda Native API)
    Seat: Implemented, but untested (so far no tester)
    VW ID: implemented & verified (WeConnect ID.)
    Ford: implemented & verified
    ID.Charger Connect & Pro: implemented & verified
    Mercedes: under development

What’s next? (looking for contributors/testers)

    Fiat: discussable
    Elli Wallbox
    Sloda Powerpass: looking for testers

Thing 	Description 	Portal 	API
myaudi 	myAudi Account thing (bridge) 	[https://myaudi.de 151](https://myaudi.de/) 	CarNet
volkswagen 	myVolkswagen Account (bridge) 	[https://myvolkswagen.de 128](https://myvolkswagen.de/) 	CarNet
skoda 	Skoda Connect Account (bridge) 	[https://www.skoda-connect.com 84](https://www.skoda-connect.com/) 	CarNet
seat 	myVolkswagen Account (bridge) 	[myVolkswagen │Anmelden & Volkswagen ID │ Volkswagen Deutschland 44](https://www.volkswagen.de/de/besitzer-und-nutzer/myvolkswagen.html) 	CarNet
vwid 	VW ID. Account (bridge) 	[https://myvolkswagen.de 128](https://myvolkswagen.de/) 	WeConnect.ID
skoda-e 	Skoda Enyaq Account (bridge) 	[https://www.skoda-connect.com 84](https://www.skoda-connect.com/) 	Skoda Native + CarNet
ford 	FordPass Account (bridge) 	[https://fordpass.com 49](https://fordpass.com/) 	FordPass
wecharge 	VW ID.Charger Account (bridge) 	[https://web-home-mobile.apps.emea.vwapps.io/ 35](https://web-home-mobile.apps.emea.vwapps.io/) 	WeCharge

Note that the VW ID. uses a different account thing than other Volkswagen and same for the Skoda Enyaq compared to other Skoda models.
Thing 	Description
cnvehicle 	CarNet Thing (Audi, VW, Skoda, SEAT
idvehicle 	VW ID. vehicle, e.g. ID.3/ID.4
sevehicle 	Skoda Enyaq vehicle
fordvehicle 	Ford vehicle
wcbox 	VW Wallbox with WeCharge service

Some verified vehicle types:
Brand 	Model 	Year 	Type 	Market 	Doorlock 	Clima 	Preheat 	Ventilation 	WinH 	HF 	Trips 	GeoA 	SpeedA 	Notes
Audi 	A6 	2020 	Diesel 	DE/DE 	yes 	n/a 	no 	no 	no 	no 	no 	no 	no 	Various services not available even with active license
Audi 	Q3 Sportback 	2020 	Gas 	DE/DE 										
Skoda 	Superb 	2020 	Hybrid 	DE/CH 										
Volkswagen 	Arteon 	2021 		DE/ 										
Volkswagen 	eGolf 	2020 	Electrical 	DE/DE 	no 	yes 	n/a 							
Volkswagen 	eGolf 	2020 	Electrical 	DE/DE 	yes 	yes 	n/a 	n/a 		yes* 				*Flash only, no honk
Volkswagen 	eUp 		Electrical 	DE/DE 										
Volkswagen 	Passat GTE 	2016 	Hybrid 	DE/NL 			n/a 	n/a 		n/a 				
Volkswagen 	Passat Va 	2016 	Diesel 	DE/NL 	yes 	n/a 	n/a 							
Volkswagen 	Tiguan 	2021 	Diesel 	DE/DE 	yes 	n/a 	yes 							
Volkswagen 	Tiguan 	2020 	Gas 	DE/SE 	yes 	n/a 	yes 	yes 	n/a 	yes 	yes 			
Volkswagen 	T-Roc Cabrio 	2020 		DE/ 										

WinH = Window Heat, HF=Honk and Flash; GeoA = Geo Alerts|SpedA = Speed Alerts
blank=unknown/untested, yes=feature available and verified, no=feature available, but not supported/doesn’t work; n/a=feature not available