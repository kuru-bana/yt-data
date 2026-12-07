# InnerTube search: クライアント別の応答構造

Cloudflare Worker が定期的に、各クライアントで `/youtubei/v1/search` を叩いた結果を記録しています (このファイルも自動生成)。

- `Innertube/search/result/<CLIENT>/<query>.json` … 取得結果そのもの (整形しただけで中身は加工なし。実行のたびに変わる)
- `Innertube/search/structure/<CLIENT>/<query>.json` … 値を除いた構造だけ。構造が変わったときだけ差分が出る

検索ワード: `ボカロ` / `vocaloid music`

> 構造は、各クライアントについて全検索ワード分の和集合です。応答は Worker (Cloudflare の IP) から、User-Agent なし・`text/plain` でアプリと同じ条件で取得しているため、地域や bot 判定によりブラウザで得られる内容と違うことがあります。

## 1. クライアント一覧

| クライアント | clientName | version | 成功 | トップレベルのキー |
|---|---|---|---|---|
| `ANDROID` | `ANDROID` | `21.26.364` | 1/1 | `contents` `displayBottomSheetSearchFilter` `estimatedResults` `header` `responseContext` `trackingParams` |
| `ANDROID_OLD` | - | - | 未取得 | - |
| `ANDROID_SDKLESS` | - | - | 未取得 | - |
| `IOS` | - | - | 未取得 | - |
| `GAPI_ANDROID` | - | - | 未取得 | - |
| `GAPI_IOS` | - | - | 未取得 | - |
| `GAPI_WEB` | `WEB` | `2.20250220.01.00` | 1/1 | `contents` `estimatedResults` `header` `responseContext` `targetId` `topbar` `trackingParams` |

## 2. 返ってくる「1件分」の形 (renderer)

| 種類 | `ANDROID` | `ANDROID_OLD` | `ANDROID_SDKLESS` | `IOS` | `GAPI_ANDROID` | `GAPI_IOS` | `GAPI_WEB` |
|---|---|---|---|---|---|---|---|
| `compactRadioRenderer` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | – |
| `compactVideoRenderer` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | – |
| `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` | – | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `shortsLockupViewModel` | – | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `videoRenderer` | – | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

## 3. `parse.ts` が読む項目の有無

### `videoRenderer`

| 項目 | `ANDROID` | `ANDROID_OLD` | `ANDROID_SDKLESS` | `IOS` | `GAPI_ANDROID` | `GAPI_IOS` | `GAPI_WEB` |
|---|---|---|---|---|---|---|---|
| `videoId` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `title.runs[].text` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `title.simpleText` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | – |
| `ownerText.runs[].text` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `ownerText.runs[].navigationEndpoint.browseEndpoint.browseId` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `longBylineText.runs[].text` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `shortBylineText.runs[].text` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `viewCountText.simpleText` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `shortViewCountText.simpleText` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `publishedTimeText.simpleText` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `lengthText.simpleText` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `thumbnail.thumbnails[].url` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `channelThumbnailSupportedRenderers.channelThumbnailWithLinkRenderer.thumbnail.thumbnails[].url` | (なし) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

## 4. 構造が同じクライアント

(完全に同じ構造のクライアントはありません)

## 5. `GAPI_WEB` との違い

### `ANDROID`

- 骨組み: このクライアントだけ 27 / 基準だけ 210 / 型が違う 0
- このクライアントだけにある renderer: `compactRadioRenderer` `compactVideoRenderer`
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (27)</summary>

- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.isSelected`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.location`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.clickTrackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.originalChipQuery`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.params`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.query`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.searchPageAccessPoint`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.style.styleType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.text.runs[].text`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.trackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].chipCloudRenderer.trackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactRadioRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactVideoRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.trackingParams`
- `contents.sectionListRenderer.continuations[].nextContinuationData.clickTrackingParams`
- `contents.sectionListRenderer.continuations[].nextContinuationData.continuation`
- `contents.sectionListRenderer.continuations[].reloadContinuationData.clickTrackingParams`
- `contents.sectionListRenderer.continuations[].reloadContinuationData.continuation`
- `contents.sectionListRenderer.targetId`
- `contents.sectionListRenderer.trackingParams`
- `displayBottomSheetSearchFilter`
- `header.searchMobileHeaderRenderer.filters.simpleSearchFilterGroupRenderer.searchFilterGroups[].allowMultipleSelections`
- `header.searchMobileHeaderRenderer.filters.simpleSearchFilterGroupRenderer.searchFilterGroups[].searchFilterOptions[].formValue`
- `header.searchMobileHeaderRenderer.filters.simpleSearchFilterGroupRenderer.searchFilterGroups[].searchFilterOptions[].label.simpleText`
- `header.searchMobileHeaderRenderer.filters.simpleSearchFilterGroupRenderer.searchFilterGroups[].searchFilterOptions[].status`
- `header.searchMobileHeaderRenderer.filters.simpleSearchFilterGroupRenderer.searchFilterGroups[].title.simpleText`
- `responseContext.rolloutToken`

</details>

<details><summary>骨組み: 基準だけ (210)</summary>

- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.continuationEndpoint.clickTrackingParams`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.continuationEndpoint.commandMetadata.webCommandMetadata.apiUrl`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.continuationEndpoint.commandMetadata.webCommandMetadata.sendPost`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.continuationEndpoint.continuationCommand.request`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.continuationEndpoint.continuationCommand.token`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.loggingDirectives.trackingParams`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].continuationItemRenderer.trigger`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.contentAspectRatio`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.contents[].shortsLockupViewModel`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.enableVerticalExpansion`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.header.sectionHeaderViewModel.headline.content`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.header.sectionHeaderViewModel.leadingAccessory.image.sources[].clientResource.imageName`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.loggingDirectives.trackingParams`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.loggingDirectives.visibility.types`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.minCollapsedItemCount`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.buttonSize`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.iconName`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.iconPosition`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.state`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.style`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.title`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.trackingParams`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showLessButton.buttonViewModel.type`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.buttonSize`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.iconName`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.iconPosition`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.state`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.style`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.title`
- `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents[].itemSectionRenderer.contents[].gridShelfViewModel.showMoreButton.buttonViewModel.trackingParams`
- … ほか 180 件 (全体は structure/ のJSONを参照)

</details>
