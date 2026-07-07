
python -c "import torch; print('CUDA可用:', torch.cuda.is_available()); print('GPU算力:', torch.cuda.get_device_capability() if torch.cuda.is_available() else None); print('Flash SDP全局开启:', torch.backends.cuda.flash_sdp_enabled()); print('SDPA函数存在:', hasattr(torch.nn.functional, 'scaled_dot_product_attention')); print('支持FlashAttention(算力>=8.0):', torch.cuda.is_available() and torch.cuda.get_device_capability()[0] >= 8)"

CUDA可用: True
GPU算力: (8, 6)
Flash SDP全局开启: True
SDPA函数存在: True
支持FlashAttention(算力>=8.0): True

follow https://github.com/Dao-AILab/flash-attention/issues/1702
cost 10+H finished in 3050
---------------------------------
next time try the follow?

conda create -yn flash_attn312 python=3.12
conda activate flash_attn312
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126
pip install packaging wheel ninja einops psutil
pip install flash-attn==2.7.4.post2 --no-build-isolation

---------------------------------

this is recommend：
https://github.com/huihui-support/flash-attention-windows
