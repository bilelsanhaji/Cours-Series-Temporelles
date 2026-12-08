# Suivre les mises à jour du cours

Les supports, les fiches et les corrigés sont mis à jour au fil du semestre.
Pour récupérer les nouveautés sans télécharger à nouveau tout le cours, vous
pouvez cloner le dépôt une fois, puis le mettre à jour régulièrement.

Vous n'avez pas Git sur votre ordinateur ? **GitHub Desktop permet de faire
la même mise à jour sans installer Git séparément.**

Adresse du dépôt :

```
https://github.com/bilelsanhaji/Cours-Series-Temporelles.git
```

## Récupérer le cours une première fois

### Avec GitHub Desktop — recommandé si Git n'est pas installé

Téléchargez et installez [GitHub Desktop](https://desktop.github.com/) (Windows
ou macOS). L'application inclut Git : vous n'avez pas à l'installer ni à
utiliser le terminal.

1. Ouvrez GitHub Desktop.
2. Choisissez **File → Clone repository… → URL**.
3. Collez l'adresse du dépôt ci-dessus.
4. Choisissez un emplacement sur votre ordinateur, puis cliquez sur **Clone**.

Évitez de placer le dossier du cours dans un dossier synchronisé par iCloud,
Dropbox ou OneDrive : ces services peuvent interférer avec les mises à jour.

### Avec le terminal — si Git est déjà installé

```bash
git clone https://github.com/bilelsanhaji/Cours-Series-Temporelles.git
cd Cours-Series-Temporelles
```

Si la commande `git` n'est pas reconnue, vous pouvez utiliser GitHub Desktop
ou installer Git :

| Système | Installation de Git |
|---|---|
| **macOS** | `xcode-select --install`, ou `brew install git` |
| **Windows** | [git-scm.com/download/win](https://git-scm.com/download/win) |
| **Linux (Ubuntu/Debian)** | `sudo apt install git` |

## Récupérer les nouveautés

Ouvrez le dépôt du cours dans GitHub Desktop, puis :

1. Cliquez sur **Fetch origin**.
2. Si des nouveautés sont disponibles, cliquez sur **Pull origin**.

Cela revient à lancer `git pull` dans le terminal. Répétez ces étapes avant
chaque séance pour avoir les derniers supports et corrigés.

Au terminal, dans le dossier du cours, la commande équivalente est :

```bash
git pull
```

> **À savoir :** RStudio ne remplace pas Git. Pour utiliser son onglet Git, Git
> doit être installé sur l'ordinateur. Si ce n'est pas le cas, utilisez plutôt
> GitHub Desktop.

## Garder son travail à part

Évitez d'écrire vos réponses directement dans les fichiers fournis avec le
cours : une mise à jour peut modifier ces fichiers. Gardez vos réponses dans
un dossier personnel séparé du dossier du cours, et faites une copie du sujet
si vous devez le compléter.

Si GitHub Desktop signale des modifications locales ou refuse la mise à jour,
ne choisissez pas de supprimer ces modifications sans les avoir sauvegardées.
Copiez d'abord votre travail dans un emplacement sûr. En cas de doute, demandez
de l'aide avant de poursuivre.

## Si vous ne pouvez pas installer GitHub Desktop

Sur la page GitHub du cours, **Code → Download ZIP** permet de télécharger les
fichiers sans installer de logiciel. En revanche, ce n'est pas un `git pull` :
il faut télécharger une nouvelle archive pour récupérer les mises à jour et
garder vous-même la bonne version.
