# Modèles génératifs avec PyTorch

TP d'IA générative : du modèle discriminatif aux modèles génératifs (AE, VAE, GAN, diffusion, autorégressif) sur MNIST.

Le notebook [`Modeles_generatifs_pytorch.ipynb`](Modeles_generatifs_pytorch.ipynb) est complété :
chaque cellule de code est précédée d'un commentaire explicatif en français, et les parties manquantes sont rédigées.

## Contenu

1. Jeu de données MNIST
2. Partie I : modèle discriminatif (classification, apprendre P(y|x))
3. Partie II : autoencodeur, espace latent et ses limites
4. Partie III : autoencodeur variationnel (VAE), reparameterization trick, génération
5. Partie IV : GAN (générateur et discriminateur)
6. Partie V : modèles de diffusion (bruitage, petit U-Net, diffusion inverse)
7. Partie VI : modèle autorégressif (PixelCNN)
8. Partie VII : comparaison synthétique des grandes familles

## Installation

```bash
pip install -r requirements.txt
jupyter notebook Modeles_generatifs_pytorch.ipynb
```
