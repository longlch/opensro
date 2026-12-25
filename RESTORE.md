# Khôi phục Silkroad (OpenSRO) trên Mac mới

Nhánh `my-setup`, tag `known-good-5d43ef307`. Dữ liệu đã build trên Google Drive khớp với tag này.
KHÔNG dùng `main` của fork: nó mới hơn tag này 85 commit trở lên, dữ liệu build có thể không khớp.

## Cần có trên Google Drive (đã nén .tar.gz)
- `silkroad-client` (client v1.150 đã giải nén, SRO_Client.exe SHA-256 `f6580bf65213c0c074efe312514c55c73040667e7a9ad1aae9b8595d48ccd3a2`)
- `generated` = `opensro/.generated` và `opensro/apps/server/.generated`
- `state` = `opensro/apps/server/.state` (nhân vật, tài khoản, khóa; giữ Drive ở chế độ riêng tư)
- `HUONG_DAN_CHAY_SILKROAD.md`

Đừng commit các file trên vào git: chúng chứa dữ liệu bản quyền của Joymax hoặc khóa.

## Các bước (Mac Apple Silicon)
```sh
brew install go node ffmpeg uv unar
npm install --global --prefix ~/.local corepack
corepack enable --install-directory ~/.local/bin pnpm

mkdir -p ~/game && cd ~/game
git clone https://github.com/longlch/opensro.git
cd opensro
git checkout known-good-5d43ef307      # hoặc: git checkout my-setup (cấu hình riêng)
```

Giải nén từ Drive về đúng chỗ:
```sh
# trong ~/game
tar -xzf silkroad-client.tar.gz                         # -> ~/game/silkroad-client
cd opensro
tar -xzf generated.tar.gz                               # -> .generated và apps/server/.generated
tar -xzf state.tar.gz                                   # -> apps/server/.state
```
(Đường dẫn bên trong file nén phải giữ nguyên tương đối so với `opensro/`.)

Cài môi trường:
```sh
cd ~/game/opensro
uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -r scripts/config/requirements-build.txt
export PATH=$HOME/.local/bin:$PATH
corepack pnpm install --frozen-lockfile
```

## Chạy
```sh
cd ~/game/opensro
export PATH=$HOME/.local/bin:$PATH SRO_PYTHON=$PWD/.venv/bin/python SRO_GAME_ROOT=$HOME/game/silkroad-client COREPACK_ENABLE_DOWNLOAD_PROMPT=0
corepack pnpm local --doctor    # chỉ kiểm tra
corepack pnpm local
```
Mở Chrome hoặc Edge: http://127.0.0.1:5180/ (tài khoản thử tester / 123123 của game local).

Nếu `--doctor` hoặc `pnpm local` báo `MISS`, làm theo gợi ý. Nếu phải build lại dữ liệu (khoảng 2 giờ):
```sh
corepack pnpm assets prepare
corepack pnpm assets doctor
corepack pnpm assets build full
corepack pnpm assets ledger
corepack pnpm task build server-game-data
corepack pnpm assets check integrity
```

## Ghi chú
- Cổng: 5180, 8787, 8788, 8791. Mac không có `setsid` và `timeout`.
- Phải chạy trong Terminal thật (stdin mở), hoặc `tail -f /dev/null | corepack pnpm local`.
- Remote: `origin` = fork của bạn, `upstream` = opensro-dev/opensro.
