Tous les messages identifient les BAL en erreur par leur cog : Error computing cog xxxxx

* **Dump API - fetch failed**

L’API de dépôt ne répond pas

* **Ban legacy API - fetch failed**

Appel vers l'ancien socle qui n'est pas passé.


* **Missing rights - districtIDs a067a7e5-1cbc-43a0-a051-c712a9d21d2d are not part of the authorized districts to be updated**

l’id-ban-commune (DistrictID) est fourni par la BAN. Les droits de publication de la BAL y sont associés. Si la commune en a généré un différent, l’accès n’est pas autorisé.  Il faut inviter la commune à récupérer le bon id-ban-commune avec l’API : [https://plateforme.adresse.data.gouv.fr/api/district/cog/{codeInsee}](https://plateforme.adresse.data.gouv.fr/api/district/cog/%7bcodeInsee%7d)

* **Multiple district IDs - BAL from district ID : 01b69c38-477d-49d1-8c8b-7d3560732c88 (cog : xxxxx) - District ids : ["01b69c38-477d-49d1-8c8b-7d3560732c88","89a01e29-8b3f-40b3-bfbc-d5111fe06368"]**

l’id-ban-commune (districtID) est fourni par la BAN. Les droits de publication de la BAL y sont associés. Il doit être unique pour l’ensemble des adresses de la commune. Cette erreur identifie que deux id-ban-commune différents sont fournis dans la BAL. 

* **Missing mainTopoID - BAL from district ID : b432525a-acae-41df-9f80-b227f8edbfe9 (cog : xxxxx) - BAL address line detail** 

il y a bien l’id-ban-commune, mais il y manque des identifiants de voie  (champ id-ban-toponyme), et/ou les identifiants d’adresse (champ id-ban-adresse). La première ligne d’adresse en erreur est indiquée dans le message.
