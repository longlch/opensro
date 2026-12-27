# Cài lại Silkroad (OpenSRO) trên một Mac mới

Nhánh `my-setup` của fork `https://github.com/longlch/opensro`. Code giống hệt tag `known-good-5d43ef307`
(commit upstream `5d43ef307`), cộng file này và cấu hình riêng (`apps/server/config/local.env`).

KHÔNG dùng `main` của fork: nó mới hơn nhiều commit, dữ liệu build trên Google Drive có thể không khớp.

## 1. Cần có sẵn
- Mac Apple Silicon (arm64). Dữ liệu và file chạy của server build cho arm64.
- Chrome hoặc Edge bản mới (cần WebGPU).
- Khoảng 40 GB trống (client 2,3 GB, dữ liệu build 5 GB, giải nén và công cụ).
- Ba file trên Google Drive (nén bằng `tar`, xem mục 6 để biết cách tạo):

| File trên Drive | Giải nén ra | Dung lượng |
| --- | --- | --- |
| `sro-client.tar.gz` | `~/game/silkroad-client` (client v1.150, đã giải nén) | ~2,3 GB |
| `sro-generated.tar.gz` | `opensro/.generated` và `opensro/apps/server/.generated` | ~5 GB |
| `sro-state.tar.gz` | `opensro/apps/server/.state` (nhân vật, tài khoản, khóa) | ~110 MB |

Giữ Drive ở chế độ riêng tư: `.state` chứa khóa và token, client là dữ liệu có bản quyền của Joymax.
Đừng commit các file này vào git.

## 2. Cài công cụ
```sh
brew install go node ffmpeg uv unar git
npm install --global --prefix ~/.local corepack
corepack enable --install-directory ~/.local/bin pnpm
export PATH=$HOME/.local/bin:$PATH
```
Node 25 không kèm Corepack nên phải cài qua npm như trên. Go tự tải đúng bản theo `apps/server/go.mod`.
Thêm `export PATH=$HOME/.local/bin:$PATH` vào `~/.zshrc` để dùng lâu dài.

## 3. Lấy code
```sh
mkdir -p ~/game && cd ~/game
git clone https://github.com/longlch/opensro.git
cd opensro
git checkout my-setup
git remote add upstream https://github.com/opensro-dev/opensro.git
```

## 4. Giải nén dữ liệu từ Drive
Tải ba file về `~/Downloads`, rồi:
```sh
cd ~/game
tar -xzf ~/Downloads/sro-client.tar.gz            # -> ~/game/silkroad-client
cd ~/game/opensro
tar -xzf ~/Downloads/sro-generated.tar.gz         # -> .generated và apps/server/.generated
tar -xzf ~/Downloads/sro-state.tar.gz             # -> apps/server/.state
```
Các file nén chứa đường dẫn tương đối so với `~/game` (client) và `~/game/opensro` (hai file còn lại).

## 5. Cài môi trường và chạy
```sh
cd ~/game/opensro
uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -r scripts/config/requirements-build.txt
corepack pnpm install --frozen-lockfile

export PATH=$HOME/.local/bin:$PATH
export SRO_PYTHON=$PWD/.venv/bin/python
export SRO_GAME_ROOT=$HOME/game/silkroad-client
export COREPACK_ENABLE_DOWNLOAD_PROMPT=0
corepack pnpm local --doctor      # chỉ kiểm tra, không khởi động gì
corepack pnpm local               # chạy game
```
Đợi dòng `Local game is ready: open http://127.0.0.1:5180/ ...`, rồi mở Chrome vào http://127.0.0.1:5180/.
Tài khoản của game local: `tester` / `123123`. Nhân vật của bạn: `longlch`.

- Phải chạy trong Terminal thật (stdin mở). Nếu cần chạy nền: `tail -f /dev/null | corepack pnpm local`.
- Dừng game: thoát nhân vật bằng menu hệ thống (Esc), rồi nhấn `Ctrl+C` trong Terminal.
- Cổng dùng: 5180, 8787, 8788, 8791. Báo cổng bận thì xem `lsof -nP -iTCP:5180 -sTCP:LISTEN`.
- Mac không có `setsid` và `timeout`.
- Nếu `--doctor` hoặc `pnpm local` báo `MISS`, làm theo gợi ý của nó.

### Nếu dữ liệu không khớp và phải build lại (khoảng 2 giờ)
Chỉ cần khi `.generated` bị mất, đổi client, hoặc đổi sang code khác tag. Lần đầu bắt buộc `build full`:
```sh
corepack pnpm assets prepare          # chuyển nhạc sang MP3 (vài phút)
corepack pnpm assets doctor
corepack pnpm assets build full
corepack pnpm assets ledger
corepack pnpm task build server-game-data
corepack pnpm assets check integrity
```

## 6. Cách tạo ba file nén (làm trên máy cũ)
Dừng game trước (thoát nhân vật, `Ctrl+C`), để các file `-wal` của save được ghi hết.
`COPYFILE_DISABLE=1` ngăn macOS chèn file `._*` rác vào file nén.
```sh
cd ~/game
COPYFILE_DISABLE=1 tar -czf ~/Desktop/sro-client.tar.gz silkroad-client
cd ~/game/opensro
COPYFILE_DISABLE=1 tar -czf ~/Desktop/sro-generated.tar.gz .generated apps/server/.generated
COPYFILE_DISABLE=1 tar -czf ~/Desktop/sro-state.tar.gz apps/server/.state
```
Sau đó tải ba file lên Drive. Có thể thay `sro-client.tar.gz` bằng file `SilkroadOnline_GlobalOfficial_v1_150.rar` (802 MB),
nhưng máy mới phải giải nén lại bằng `unar` vào `~/game/silkroad-client`.
Mã băm `SRO_Client.exe` của bản đang dùng: `f6580bf65213c0c074efe312514c55c73040667e7a9ad1aae9b8595d48ccd3a2`
(kiểm: `shasum -a 256 ~/game/silkroad-client/SRO_Client.exe`).

Nên sao lưu `.state` định kỳ sau mỗi phiên chơi dài:
`cp -cR apps/server/.state ~/game/opensro-save-$(date +%Y%m%d)` (khi game đã dừng).

## 7. Cấu hình riêng đã đặt trong nhánh này
`apps/server/config/local.env` có thêm dòng:
```
SRO_GM_CHARACTERS=global-official:longlch
```
Nhân vật `longlch` là GM. Mở GM console bằng **Shift + `** (phím dấu huyền), rồi gõ lệnh:
`/SETSPEED 150` (chạy nhanh, chỉ khi đi bộ), `/SILK longlch 1000` (cộng silk), `/MAKEITEM <mã> <số lượng>`.
Gõ lệnh vào khung chat thường thì KHÔNG chạy.

Các switch có thể thêm vào cùng file `local.env` (khởi động lại game sau khi sửa):
- `SRO_AUTO_MACRO=on`: bật SRO Macro (Auto Hunt). Auto Potion gốc (phím T) không cần.
- `SRO_BETA_GROWTH=on` cùng `SRO_BETA_SKILL_EXP_RATE`, `SRO_BETA_GOLD_RATE`: tăng skill EXP (SP), gold, EXP và đồ rơi.
  Chưa bật. Bật là level lên rất nhanh.
- `SRO_AI_CARAVANS=on` và `SRO_AGENT_BRAIN=hardcoded`: bật thương nhân, bảo tiêu, đạo tặc AI
  (xem `docs/features/AI_CARAVANS.md`). Chưa bật.

## 8. Lỗi đã biết
- Cửa sổ Quest trống: client cần layout từ client v1.696 (`SRO_V1696_ROOT`), mà dữ liệu hiện có chỉ từ v1.150.
  Cách vòng: nói chuyện với NPC giao quest, bật Experimental > Map and minimap > Quest target markers,
  hoặc `/COMPQ <mã quest>` trong GM console.
- World map (M) không in tên NPC; chỉ có icon quest NPC của quest đang theo dõi.
- Bản mặc định: cap level 90, giao diện chỉ tiếng Anh, chỉ chạy trên trình duyệt WebGPU.
- `SRO_Client.exe` gốc không kết nối được vào server này.

## 9. Cập nhật code về sau (tùy chọn)
Hiện đang dùng commit upstream `5d43ef307`. Cập nhật sẽ làm thay đổi dữ liệu và có thể phải build lại 2 giờ,
nên sao lưu `.generated` và `.state` trước (`cp -cR`, gần như không tốn dung lượng), rồi:
```sh
git fetch upstream
git merge upstream/main     # hoặc làm việc trên nhánh mới
corepack pnpm local --doctor
```
Muốn quay về bản đang dùng: `git checkout known-good-5d43ef307` (cùng code, không có file này).

## 10. Pháp lý
Bạn cần có quyền dùng client Joymax. OpenSRO theo AGPL-3.0; giữ dòng "Powered by OpenSRO".
Không phân phối lại dữ liệu đã build từ client.
