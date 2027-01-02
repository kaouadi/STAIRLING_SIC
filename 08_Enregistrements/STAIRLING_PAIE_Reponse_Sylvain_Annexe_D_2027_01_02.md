Bonjour Sylvain, merci, c'est bien ça pour les acomptes. L'Annexe D est à jour sur tes trois points :
STAIRLING_SIC_Annexe_D_Paie-v001_draft_5.docx (remplace le draft_1)
https://drive.google.com/file/d/1Pjl3DqF9XDVcm5MkA8s6r-B5N6pjsFG0/view

1. Virement de fin de mois : date de l'ordre, donc 31/01, et retenue sur le bulletin de janvier, car l'acompte paie le travail de janvier. L'écart avec la date de règlement est suivi au rapprochement bancaire. Si le virement est rejeté, l'écriture est contrepassée.
→ § 3.2 et contrôle P3

2. Banque : oui, crédite le 51200AW pour tous les virements aux chauffeurs (acomptes, net, frais et prime). Le CA des plateformes arrive sur le 51200SG, qui alimente Airwallex par le 580000 : débit 580000 / crédit 51200SG, puis débit 51200AW / crédit 580000.
→ § 2.1, écritures D1, D2, D8, D14 et D15

3. Sous-comptes des organismes : finalement non, on n'en crée pas. L'URSSAF, les caisses et la DGFiP sont payées directement depuis le 51200AW, au moment du prélèvement : débit 431000, 437000 ou 442100 / crédit 51200AW. Retire-les aussi de la spec EB-SIP-068.1.
→ § 6.3, écriture D10, et contrôle P5

Garde le numéro 51200AW paramétrable : l'expert-comptable doit le confirmer.

Peux-tu m'envoyer la spec EB-SIP-068.1 quand tu l'auras reprise ? Je vérifierai qu'elle correspond à l'Annexe D.
