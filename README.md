## Image Captioning with BLIP

This notebook implements **image captioning** using a pretrained **BLIP (Bootstrapping Language-Image Pretraining)** Transformer model from Hugging Face. The system generates a natural-language description of an input image.

### How it works
1. **Image loading**  
   An image is loaded using `PIL`.

2. **Preprocessing**  
   `BlipProcessor` resizes, normalizes, and converts the image into PyTorch tensors compatible with the model.

3. **Caption generation**  
   `BlipForConditionalGeneration` encodes the image with a vision encoder and generates a caption using a language decoder.

4. **Decoding**  
   The generated token IDs are decoded into human-readable text.

### Key points
- Uses a **pretrained multimodal Transformer** (no training required)
- Demonstrates **vision–language integration**
- Performs **zero-shot caption generation** on unseen images

