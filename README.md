# Dépôt de mises à jour Kerys

Dépôt APT **signé** qui distribue les paquets `kerys-*` de Kerys 2.0 « Nova ».
Ce dépôt ne contient **que des paquets compilés** ; le code source est public : <https://github.com/billy71-hope/kerys>.

## Paquets

| Paquet | Contenu |
|---|---|
| `kerys-radar` | Radar, Sentinelle, Radar Wi-Fi, Radar Web, Trafic |
| `kerys-console` | Console `kerys`, durcissement, panique, anonymat, missions |
| `kerys-ia` | Assistant KerysAI |
| `kerys-applications` | Applications graphiques : Centre de contrôle, Missions, Bouclier, Anonymat, Coffres |
| `kerys-identite` | Identité visuelle, accueil, guide d'utilisation, configuration de ce dépôt |

## Utilisation

Sur Kerys, le dépôt est déjà configuré :

```sh
sudo kerys update
```

Sur un autre système Debian ou Kali, à vos risques :

```sh
sudo curl -fsSLo /usr/share/keyrings/kerys-archive-keyring.gpg \
  https://billy71-hope.github.io/kerys-updates/kerys-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/kerys-archive-keyring.gpg] https://billy71-hope.github.io/kerys-updates stable main" \
  | sudo tee /etc/apt/sources.list.d/kerys.list
sudo apt update && sudo apt install kerys-radar
```

## Clé de signature

Empreinte : `D9F6 7454 5EE7 8C28 298E  161B 6D85 B2BB A5AC 95D6` (ed25519, valable jusqu'au 5 décembre 2031).

Vérifiez cette empreinte avant d'importer la clé. APT refuse tout index dont la signature ne correspond pas.

## Avertissement

Les outils Kerys sont destinés aux tests d'intrusion **autorisés**, à la défense et à l'administration de réseaux. Leur usage sur un système sans l'autorisation écrite de son propriétaire est illégal.
