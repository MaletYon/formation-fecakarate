# FRF_FECAKARATE · Formation continue des responsables fédéraux

<p><img src="ndap-sukulu/img/fecakarate_logo.png" alt="Logo de la FECAKARATE" height="64"></p>

Fédération camerounaise de karaté (FECAKARATE).

Formation continue des responsables fédéraux de tout niveau, en 17 modules, avec sa salle de classe NDAP SUKULU chiffrée, sur le modèle des formations OPJ-APJ et RESUC. Chaque responsable repasse chaque trimestre les modules de son parcours. Chaque rapport type est un lab : le participant reçoit les pièces d'une ligue fictive, remplit le modèle de rapport et reporte ses indicateurs.

**Accès réservé.** Le contenu ne s'ouvre qu'avec l'identifiant et le mot de passe remis par le Secrétaire général de la Fédération.

| Utilisation | Adresse |
|---|---|
| Adresse de secours, à donner en premier | [https://raw.githack.com/MaletYon/formation-fecakarate/main/ndap-sukulu/](https://raw.githack.com/MaletYon/formation-fecakarate/main/ndap-sukulu/) |
| En ligne | [https://maletyon.github.io/formation-fecakarate/ndap-sukulu/](https://maletyon.github.io/formation-fecakarate/ndap-sukulu/) |
| Sur téléphone (fiches seulement) | [https://raw.githack.com/MaletYon/formation-fecakarate/main/ndap-sukulu/telephone/](https://raw.githack.com/MaletYon/formation-fecakarate/main/ndap-sukulu/telephone/) |
| Sans Internet | archive `ndap-sukulu/NDAP_SUKULU_FRF_ordinateur.zip` |

Le dépôt public ne contient que le paquet scellé et la page de vérification des attestations. Aucun corrigé, aucune banque en clair, aucune donnée du registre des licenciés.

## Contenu du dossier de travail (privé)

| Élément | Contenu |
|---|---|
| `FRF_Guides_du_participant.pdf` | Les 17 guides réunis, un signet par module, remis dans la salle de classe |
| `guides/`, `catalogue/`, `presentations/`, `videos/` | Guides LaTeX des modules, catalogue, présentations de séance, vidéos |
| `exercices/`, `corrige/` | Fiches d'exercices et corrigés, jamais publiés |
| `fiches_telephone/`, `quiz/`, `attestations/` | Fiches pour téléphone, quiz sans réponses, modèle d'attestation |
| `generateurs/` | Générateurs des modules, des présentations, des vidéos et des attestations |
| `outils/` | `publier_ndap.py` (reconstruit et scelle le paquet), `banques.py` (banques JSON vers NDAP SUKULU), `gen_labs.py` (rapports types en labs) |
| `ndap-sukulu/`, `verification/` | Paquet publié, scellé |

Les banques, les labs, leurs corrigés et les comptes vivent dans `COURS\Prototypes\Ndap Sukulu\cours\FECAKARATE` ; les comptes et la clé du contenu dans son sous-dossier `acces`, jamais publié.

## Mettre à jour

1. Banques : `py outils/banques.py corrige "..\..\Prototypes\Ndap Sukulu\cours\FECAKARATE\banques"`.
2. Labs : `py outils/gen_labs.py <labs> <corriges> generateurs\rapport_types` (dossiers de `cours\FECAKARATE`).
3. Paquet : `py outils/publier_ndap.py`.
4. Vraie classe : déposer `identifiants.js` et le CSV de l'espace enseignant dans `cours\FECAKARATE\acces`, lancer `fusionner_identifiants.py FECAKARATE`, puis `publier_ndap.py`.
