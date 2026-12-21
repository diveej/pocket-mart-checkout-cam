# Checkout Cam

Pocket Mart's Checkout Cam, for Starter School's Snack Checkout Challenge: teach your webcam your snacks from example photos, ring them up on a receipt with a beep, set a "sure enough" cutoff that calls staff when the camera isn't sure, and record a 30-second clip of the checkout.

One static page. It needs a webcam. Your photos, prices and receipt stay in your own browser (localStorage); nothing is uploaded anywhere. The 30-second clip holds only the camera view and the receipt, plus the page's own beeps (never the microphone), and it is saved to your own computer.

How it decides: a ready-made picture model turns each picture into 1,280 numbers. For every new picture, the page finds the 10 example photos with the closest numbers. The class with the most of those 10 wins, and "how sure" is how many of the 10 agree (9 of 10 = 90% sure).

## Credits
- [TensorFlow.js](https://github.com/tensorflow/tfjs) 4.22.0 (Apache 2.0), served from this repo.
- Picture model: MobileNet V2 (alpha 0.35, 224 × 224, no top), the Keras Applications weights (Apache 2.0), in the TensorFlow.js copy that Google's Teachable Machine uses (storage.googleapis.com/teachable-machine-models), served from this repo.
