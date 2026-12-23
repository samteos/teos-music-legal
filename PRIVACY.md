# Политика конфиденциальности TEOS MUSIC

Эта политика описывает работу TEOS MUSIC для Windows, начиная с версии 0.5.6. По вопросам доступа, исправления и удаления данных можно обратиться к сопровождающему проекта через профиль GitHub samteos.

## Данные на устройстве

Плеер хранит в профиле Windows настройки, выбранные папки, каталог треков, плейлисты, избранное, историю прослушивания, кэш обложек и музыки. При подключении сервисов сохраняются данные сеанса, например токены или cookies. Плеер использует их для входа в подключённый сервис, синхронизации и воспроизведения. Файл резервной копии может содержать данные входа и историю.

## Запросы к сервисам

При входе, поиске, получении обложек и текстов, синхронизации и воспроизведении плеер обращается к соответствующим музыкальным сервисам и поставщикам данных. Получатели могут видеть IP-адрес, параметры запроса, данные сеанса при авторизованном запросе и идентификатор запрошенного трека. Их хранение и использование регулируются правилами этих сервисов.

## Профиль TEOS MUSIC

Синхронизация профиля включается по выбору пользователя. Сервер профилей исходного проекта Awase получает токен SoundCloud для входа, данные профиля, время прослушивания и, если включена соответствующая настройка приватности, текущий трек. Видимость сведений о профиле и прослушивании зависит от настроек. Сервис обмена плейлистами получает название, обложку и метаданные треков, если вы публикуете ссылку на плейлист.

## Discord

При включённом Discord RPC плеер передаёт настольному клиенту Discord сведения о статусе, включая название и исполнителя трека, обложку и позицию воспроизведения в зависимости от настроек. Кто увидит активность, определяется настройками Discord. Для этой функции TEOS MUSIC использует Application ID. Данные входа в Discord плееру не требуются.

## Управление данными и удаление

Отключить интеграции можно в настройках. Кэш можно очистить отдельно. Для удаления локальной библиотеки и данных входа воспользуйтесь сбросом данных и снимите флажок сохранения авторизации. Резервные копии удаляются там, где их сохранили. Данные, уже переданные внешним сервисам, хранятся по их правилам. По запросу об удалении серверных данных профиля или общей ссылки укажите сопровождающему проекта, что требуется удалить. Не прикладывайте токены, cookies или пароли.

---

# TEOS MUSIC Privacy Policy

This policy describes TEOS MUSIC for Windows starting with version 0.5.6. To request access, correction or deletion, contact the project maintainer through the GitHub profile samteos.

## Local data

The player keeps settings, selected folder paths, the track catalog, playlists, favorites, listening history, and cached artwork and audio in your Windows profile. It stores session data such as tokens or cookies when you connect music services, and uses it to access, sync and play your library. Backups can contain credentials and listening history.

## External services and profiles

Signing in, searching, loading artwork and lyrics, syncing and playing tracks send requests to music services and data providers. Recipients can receive your IP address, request parameters, track IDs and credentials for authorized requests. They handle their own retention and processing.

When you opt into profile sync, the upstream Awase profile service receives your SoundCloud token for sign-in, profile information, listening time and, if enabled in the profile privacy settings, your current track. Sharing a playlist sends its name, artwork and track metadata to that service.

## Discord

Discord RPC sends track metadata, artwork and playback status to the desktop Discord client according to your preferences. Your Discord activity settings govern visibility. TEOS MUSIC uses an Application ID for this feature.

## Data controls

You can disconnect services, turn off profile sync and Discord RPC, and clear the cache. To remove local records and credentials, reset the player with the option to keep credentials deselected. Delete backup copies where you saved them. External services apply their own retention rules. Contact the maintainer to request deletion of remote profile data or shared links. Leave tokens, cookies and passwords out of your request.
