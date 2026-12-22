# VAE vs GAN

Compare a convolutional VAE and a GAN on a CIFAR-10 cats-and-dogs subset.

## Result

Saved notebook output:

| Model | MSE |
|---|---|
| VAE | 0.0901 |
| GAN | 0.1919 |

On this run the VAE reconstruction error is lower. GAN samples can look sharper and still score a worse pixel MSE.

## What it does

- VAE encoder–decoder with KL regularization, latent size 100
- GAN generator plus similarity discriminator
- Train both, then compare MSE and sample grids

## Run

```powershell
git clone https://github.com/saadamir1/vae-gan-comparison.git
cd vae-gan-comparison
pip install -r requirements.txt
```

Open `vae-gan-comparison.ipynb` and run the cells in order.

## Limits

- MSE is a reconstruction metric. It is not a full image-quality study.
- No hosted demo.

## License

MIT.
