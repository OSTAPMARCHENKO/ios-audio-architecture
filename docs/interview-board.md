# Дошка зі співбесіди про Spotify

Залишив собі таймкоди й назви блоків з Excalidraw. Так можу повернутися до конкретного моменту співбесіди й звірити його зі своїми [рішеннями по модулях](architecture.md).

| Кадр | Що видно на дошці |
| --- | --- |
| [00:28](https://www.youtube.com/watch?v=7To_oZqqWis&t=28s) | Три макети поряд: Your Library, Playlist / Album, Playback. |
| [19:18](https://www.youtube.com/watch?v=7To_oZqqWis&t=1158s) | Вимоги, API колекцій і моделі даних, зокрема CollectionSummary та CollectionDetail. |
| [24:26](https://www.youtube.com/watch?v=7To_oZqqWis&t=1466s) | Окремі записи для PlayableItem та PlayableAsset. Запит stream-info, маніфест і сегменти HLS. |
| [31:00](https://www.youtube.com/watch?v=7To_oZqqWis&t=1860s) | Початкова схема Library, поділ на Presentation / Biz Logic / Data Layer, локальна база з позначкою SSOT. |
| [40:15](https://www.youtube.com/watch?v=7To_oZqqWis&t=2415s) | Плеєр, resolver, MediaAPIClient, CDN і два локальні файлові сховища. |
| [44:30](https://www.youtube.com/watch?v=7To_oZqqWis&t=2670s) | Три гілки View → ViewModel, Navigator, Queue та зв’язок CollectionDetailViewModel із PlayerService. |
| [56:25](https://www.youtube.com/watch?v=7To_oZqqWis&t=3385s) | До гілки плеєра додано PlayableItem Repo під час наскрізного розбору відтворення. |

## Макети екранів

| Макет у відео | Що намальовано |
| --- | --- |
| **Your Library** | Сортування Recent. Окремі рядки для улюблених треків, подкасту, альбому та плейлиста. Рядок має мініатюру, назву і підпис. |
| **Playlist / Album** | Велика обкладинка, назва, виконавець, дата альбому, кнопка Play і список треків. |
| **Playback** | Назва колекції, велика обкладинка, поточний трек і виконавець, шкала з часом, Shuffle / Prev / Play / Next. |

Кнопку явного завантаження погодили під час уточнення вимог. У початкових макетах її немає. [05:22](https://www.youtube.com/watch?v=7To_oZqqWis&t=322s)

## API і моделі на дошці

| Маршрут | Що повертає в ескізі |
| --- | --- |
| `/me/library` | Сторінку LibraryItem і наступний курсор. На вході обговорили сортування, курсор і ліміт. |
| `/collections/{id}?cursor=…` | CollectionSummary, CollectionDetail і сторінку PlayableItem. |
| `/item/{id}` | PlayableItem, трек або епізод. |
| `/item/{id}/stream-info` | Тип HLS, manifestUrl і expiresAt. |

PlayableItem описує сам трек або епізод. PlayableAsset містить ID та інформацію, потрібну для запуску. У нижній частині дошки кандидат окремо ескізує маніфест HLS, варіанти якості та URL сегментів. Схему видачі маніфестів він обговорює концептуально. Для власної реалізації слід уточнити її окремо. [07:36](https://www.youtube.com/watch?v=7To_oZqqWis&t=456s) · [24:26](https://www.youtube.com/watch?v=7To_oZqqWis&t=1466s)

## Як читати основну дошку

На дошці три колонки: **Presentation**, **Biz Logic**, **Data Layer**. Я читаю їх окремими гілками. Біля екранів стоїть Navigator. Позначка **SSOT** на LocalDB означає, що UI бере метадані з одного джерела. [31:00](https://www.youtube.com/watch?v=7To_oZqqWis&t=1860s) · [44:30](https://www.youtube.com/watch?v=7To_oZqqWis&t=2670s)

### 1. Каталог і локальні дані

```mermaid
flowchart TD
    N["Navigator"] -.-> L["LibraryView"]
    N -.-> C["CollectionDetailView"]
    L --> LV["LibraryViewModel"]
    C --> CV["CollectionDetailViewModel"]
    LV --> LR["LibraryRepo"]
    CV --> CR["CollectionRepo"]
    LR --> LS["LibraryStore"]
    LR --> CS["CollectionStore"]
    CR --> CS
    CR --> IS["PlayableItemStore"]
    LS --> DB["LocalDB · GRDB · SSOT"]
    CS --> DB
    IS --> DB
    LR --> API["API Client"]
    API --> G["API Gateway"]
    G --> S["API Servers"]
    classDef main fill:#dbeafe,stroke:#2563eb,color:#172554
    class LR,CR,DB main
```

Пунктир біля Navigator показує його роль у навігації. Гілка API Client → Gateway → Servers підписана окремо від локальної бази. Потік Library при запуску кандидат пізніше описує словами: підписка на локальний запит, відображення кешу, мережевий refresh, запис у базу і нова подія для ViewModel. [44:41](https://www.youtube.com/watch?v=7To_oZqqWis&t=2681s)

### 2. Спільний плеєр

```mermaid
flowchart TD
    V["PlayerView"] --> VM["PlayerViewModel"]
    VM --> P["PlayerService"]
    CD["CollectionDetailViewModel"] --> P
    P --> Q["Queue"]
    P --> E["PlayerEngine"]
    E --> AV["AVPlayer"]
    P --> IR["PlayableItem Repo"]
    IR --> IS["PlayableItemStore"]
    IR --> API["API Client"]
    P --> R["PlaybackAssetResolver"]
    R --> D["DownloadStore"]
    R --> M["MediaAPIClient"]
    M --> H["HLS CDN"]
    classDef main fill:#dbeafe,stroke:#2563eb,color:#172554
    class P,Q,R main
```

Гілка від CollectionDetailViewModel дає почати відтворення на екрані колекції. Той самий PlayerService обслуговує PlayerViewModel. PlayerEngine обгортає AVPlayer. PlayableItem Repo з’являється після того, як кандидат проходить від першої дії до реального медіаресурсу і помічає потребу отримувати метадані треку локально або з API. [43:15](https://www.youtube.com/watch?v=7To_oZqqWis&t=2595s) · [56:25](https://www.youtube.com/watch?v=7To_oZqqWis&t=3385s)

### 3. Завантаження й файловий кеш

```mermaid
flowchart TD
    VM["PlayerViewModel"] --> DS["DownloadService"]
    DS --> D["DownloadStore"]
    DS --> PIN["LocalFileStore для явних завантажень"]
    DS --> CACHE["LocalFileStore для нещодавнього аудіо"]
    R["PlaybackAssetResolver"] --> D
    classDef main fill:#dbeafe,stroke:#2563eb,color:#172554
    class DS,D main
```

На дошці видно спільний індекс DownloadStore й два блоки LocalFileStore. В інтерв’ю спочатку обговорюють LRU, потім відділяють явні завантаження від тимчасового кешу, бо користувач очікує знайти завантажене аудіо без мережі. Озвучені обсяги є прикладами для дискусії. [38:18](https://www.youtube.com/watch?v=7To_oZqqWis&t=2298s) · [40:15](https://www.youtube.com/watch?v=7To_oZqqWis&t=2415s)

## Що переношу у свій варіант

Залишаю окремі ролі каталогу, спільного плеєра й завантажень. Відео показує, як ці блоки знайшли під час розбору реальних дій. Мої [схеми взаємодії](flows.md) переводять цей розбір у кроки. У них я окремо записав, що роблю при помилках, буферизації та скасуванні завантаження.
