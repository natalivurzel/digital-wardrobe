# Wardrobe — shared cloud version

## Features
- Shared wardrobe for two devices via a private invitation link.
- Supabase anonymous authentication with persisted browser session and token refresh.
- Shared home / going-out clothing sections.
- Wishlist with optional price and purchase URL.
- Cloud photo storage; original photos and background-removed versions are stored separately.
- Outfit studio with drag, pinch-to-resize and two-finger rotation.
- Shared saved looks and full JSON backup including photo files.

## Supabase setup already expected
This app expects the SQL setup previously run in the Supabase project:
- `wardrobe_rooms`, `wardrobe_members`, `wardrobe_items`, `wardrobe_shared_state`
- RPC functions `create_wardrobe_room()` and `join_wardrobe_room(token text)`
- private Storage bucket `wardrobe-photos` with room-member policies
- Realtime publication for `wardrobe_shared_state`
- Anonymous sign-ins enabled

## Publish on GitHub Pages
Upload all files from this folder to the repository root, replacing the old files. Keep the repository on HTTPS (GitHub Pages does this automatically).

On first open, choose **Create shared wardrobe**. The app copies a private invitation URL; send it to the second person. They open it once on their own browser. After that, the Supabase anonymous session is persisted on each device.

## Important
- Anyone who has the invitation URL can join and edit the shared wardrobe. Share it privately.
- Do not clear browser/site data or use private browsing: that can remove the anonymous session. If a device loses its session, open the invitation link again to join.
- Full backup downloads item data and original/cutout image files into one JSON file. Keep it in a safe cloud drive; it may be large.
- Background removal loads its AI model from the internet on first use and can be memory-intensive on phones.
- Supabase Free has storage and database limits; monitor usage in the Supabase dashboard.


## Массовая загрузка (v2)
- В разделе гардероба нажмите «До 10 фото», чтобы выбрать до десяти изображений за один раз.
- Для автоматических предложений категорий нажмите «Распознать типы вещей». При первом запуске браузер загружает большую модель CLIP; работа зависит от скорости интернета и мощности устройства. Результаты нужно проверить вручную.
- «Удалить фон у всех» обрабатывает фотографии по очереди. Оригиналы сохраняются отдельно, обработанные версии загружаются в закрытое облачное хранилище.
- Перед сохранением можно изменить название, раздел (домашняя одежда / на выход), категорию и подкатегорию каждой вещи.
- Кнопка «Добавить выбранные» сохраняет все карточки в общий гардероб.
