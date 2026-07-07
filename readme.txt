python -c "import torch; print('CUDA可用:', torch.cuda.is_available()); print('GPU算力:', torch.cuda.get_device_capability() if torch.cuda.is_available() else None); print('Flash SDP全局开启:', torch.backends.cuda.flash_sdp_enabled()); print('SDPA函数存在:', hasattr(torch.nn.functional, 'scaled_dot_product_attention')); print('支持FlashAttention(算力>=8.0):', torch.cuda.is_available() and torch.cuda.get_device_capability()[0] >= 8)"

CUDA可用: True
GPU算力: (8, 6)
Flash SDP全局开启: True
SDPA函数存在: True
支持FlashAttention(算力>=8.0): True
