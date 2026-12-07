# Dépôt de mises à jour hopOS

Dépôt APT **signé** qui distribue les paquets `hopos-*` de hopOS 2.0 « Nova ».
Ce dépôt ne contient **que des paquets compilés** ; le code source est public : <https://github.com/billy71-hope/hopos>.

## Paquets

| Paquet | Contenu |
|---|---|
| `hopos-radar` | Radar, Sentinelle, Radar Wi-Fi, Radar Web, Trafic |
| `hopos-console` | Console `hopos`, durcissement, panique, anonymat, missions |
| `hopos-ia` | Assistant hopAI |
| `hopos-applications` | Applications graphiques : Centre de contrôle, Missions, Bouclier, Anonymat, Coffres |
| `hopos-identite` | Identité visuelle, accueil, guide d'utilisation, configuration de ce dépôt |

## Utilisation

Sur hopOS, le dépôt est déjà configuré :

```sh
sudo hopos update
```

Sur un autre système Debian ou Kali, à vos risques :

```sh
sudo curl -fsSLo /usr/share/keyrings/hopos-archive-keyring.gpg \
  https://billy71-hope.github.io/hopos-updates/hopos-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hopos-archive-keyring.gpg] https://billy71-hope.github.io/hopos-updates stable main" \
  | sudo tee /etc/apt/sources.list.d/hopos.list
sudo apt update && sudo apt install hopos-radar
```

## Clé de signature

Empreinte : `D9F6 7454 5EE7 8C28 298E  161B 6D85 B2BB A5AC 95D6` (ed25519, valable jusqu'au 5 décembre 2031).

Vérifiez cette empreinte avant d'importer la clé. APT refuse tout index dont la signature ne correspond pas.

## Avertissement

Les outils hopOS sont destinés aux tests d'intrusion **autorisés**, à la défense et à l'administration de réseaux. Leur usage sur un système sans l'autorisation écrite de son propriétaire est illégal.
