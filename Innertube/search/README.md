# InnerTube search: クライアント別の応答構造

Cloudflare Worker が定期的に、各クライアントで `/youtubei/v1/search` を叩いた結果を記録しています (このファイルも自動生成)。

- `Innertube/search/result/<CLIENT>/<query>.json` … 取得結果そのもの (整形しただけで中身は加工なし。実行のたびに変わる)
- `Innertube/search/structure/<CLIENT>/<query>.json` … 値を除いた構造だけ。構造が変わったときだけ差分が出る

検索ワード: `ボカロ` / `vocaloid music`

> 構造は、各クライアントについて全検索ワード分の和集合です。応答は Worker (Cloudflare の IP) から、User-Agent なし・`text/plain` でアプリと同じ条件で取得しているため、地域や bot 判定によりブラウザで得られる内容と違うことがあります。

## 1. クライアント一覧

| クライアント | clientName | version | 成功 | トップレベルのキー |
|---|---|---|---|---|
| `ANDROID` | `ANDROID` | `21.26.364` | 2/2 | `contents` `displayBottomSheetSearchFilter` `estimatedResults` `frameworkUpdates` `header` `responseContext` `trackingParams` |
| `ANDROID_OLD` | `ANDROID` | `20.10.38` | 2/2 | `contents` `displayBottomSheetSearchFilter` `estimatedResults` `frameworkUpdates` `header` `responseContext` `trackingParams` |
| `ANDROID_SDKLESS` | `ANDROID` | `20.10.38` | 2/2 | `contents` `displayBottomSheetSearchFilter` `estimatedResults` `frameworkUpdates` `header` `responseContext` `trackingParams` |
| `IOS` | `IOS` | `21.26.3` | 2/2 | `contents` `estimatedResults` `frameworkUpdates` `header` `responseContext` `trackingParams` |
| `GAPI_ANDROID` | `ANDROID` | `20.03.35` | 2/2 | `contents` `displayBottomSheetSearchFilter` `estimatedResults` `frameworkUpdates` `header` `responseContext` `trackingParams` |
| `GAPI_IOS` | `IOS` | `20.03.02` | 2/2 | `contents` `estimatedResults` `frameworkUpdates` `header` `responseContext` `trackingParams` |
| `GAPI_WEB` | `WEB` | `2.20250220.01.00` | 2/2 | `contents` `estimatedResults` `header` `responseContext` `targetId` `topbar` `trackingParams` |

## 2. 返ってくる「1件分」の形 (renderer)

| 種類 | `ANDROID` | `ANDROID_OLD` | `ANDROID_SDKLESS` | `IOS` | `GAPI_ANDROID` | `GAPI_IOS` | `GAPI_WEB` |
|---|---|---|---|---|---|---|---|
| `compactPlaylistRenderer` | ✅ | ✅ | ✅ | – | ✅ | – | – |
| `compactRadioRenderer` | ✅ | ✅ | ✅ | – | ✅ | – | – |
| `compactVideoRenderer` | ✅ | ✅ | ✅ | – | ✅ | – | – |
| `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` | – | – | – | – | – | – | ✅ |
| `shortsLockupViewModel` | – | – | – | – | – | – | ✅ |
| `videoRenderer` | – | – | – | – | – | – | ✅ |

## 3. `parse.ts` が読む項目の有無

### `videoRenderer`

| 項目 | `ANDROID` | `ANDROID_OLD` | `ANDROID_SDKLESS` | `IOS` | `GAPI_ANDROID` | `GAPI_IOS` | `GAPI_WEB` |
|---|---|---|---|---|---|---|---|
| `videoId` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `title.runs[].text` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `title.simpleText` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | – |
| `ownerText.runs[].text` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `ownerText.runs[].navigationEndpoint.browseEndpoint.browseId` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `longBylineText.runs[].text` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `shortBylineText.runs[].text` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `viewCountText.simpleText` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `shortViewCountText.simpleText` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `publishedTimeText.simpleText` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `lengthText.simpleText` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `thumbnail.thumbnails[].url` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |
| `channelThumbnailSupportedRenderers.channelThumbnailWithLinkRenderer.thumbnail.thumbnails[].url` | (なし) | (なし) | (なし) | (なし) | (なし) | (なし) | ✅ |

## 4. 構造が同じクライアント

(完全に同じ構造のクライアントはありません)

## 5. `GAPI_WEB` との違い

### `ANDROID`

- 骨組み: このクライアントだけ 1698 / 基準だけ 230 / 型が違う 0
- このクライアントだけにある renderer: `compactPlaylistRenderer` `compactRadioRenderer` `compactVideoRenderer`
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (1698)</summary>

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
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactPlaylistRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactRadioRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactVideoRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.identifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.uniqueLoggingIdentifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableAiDisclosureForAdTextImageInnertube`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableCardifiedBasicImmersive`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableCompactSurveyA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableConditionalRenderingForDelayedDescription`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableDarkInstreamCompactSurveyInLightMode`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableEngagementHeaderFocusableA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFeedCompactSurvey`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFeedCompactSurveyA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFeedCompactSurveyColorSampling`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFixAdAvatarMonogramFontSize`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFixMiniAppAdCompanionBannerPopulator`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableMinWindowHeightGateOnReelsAdFlexCard`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enablePanelCarouselAdAvatarLockupRtlFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enablePartnershipAdsInStream`
- … ほか 1668 件 (全体は structure/ のJSONを参照)

</details>

<details><summary>骨組み: 基準だけ (230)</summary>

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
- … ほか 200 件 (全体は structure/ のJSONを参照)

</details>

### `ANDROID_OLD`

- 骨組み: このクライアントだけ 273 / 基準だけ 230 / 型が違う 0
- このクライアントだけにある renderer: `compactPlaylistRenderer` `compactRadioRenderer` `compactVideoRenderer`
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (273)</summary>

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
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactPlaylistRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactRadioRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactVideoRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.identifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.uniqueLoggingIdentifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.accessibilityText`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.avatarImageSize`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.endpoint.innertubeCommand.browseEndpoint.browseId`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.endpoint.innertubeCommand.browseEndpoint.canonicalBaseUrl`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.endpoint.innertubeCommand.clickTrackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.image.processor.borderImageProcessor.circular`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.image.sources[].height`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.image.sources[].url`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.avatar.image.sources[].width`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.handle`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.menuOnTap.innertubeCommand.clickTrackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuNavigationItemRenderer.icon.iconType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuNavigationItemRenderer.navigationEndpoint.clickTrackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactChannelModel.compactChannelData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuNavigationItemRenderer.navigationEndpoint.shareEntityEndpoint.serializedShareEntity`
- … ほか 243 件 (全体は structure/ のJSONを参照)

</details>

<details><summary>骨組み: 基準だけ (230)</summary>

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
- … ほか 200 件 (全体は structure/ のJSONを参照)

</details>

### `ANDROID_SDKLESS`

- 骨組み: このクライアントだけ 559 / 基準だけ 230 / 型が違う 0
- このクライアントだけにある renderer: `compactPlaylistRenderer` `compactRadioRenderer` `compactVideoRenderer`
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (559)</summary>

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
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactPlaylistRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactRadioRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactVideoRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.identifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.uniqueLoggingIdentifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.disableShortsImageAdsTooltip`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableAiDisclosureForAdTextImageInnertube`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableCardifiedBasicImmersive`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableCarouselZeroWidthFallback`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableCompactSurveyA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableConditionalRenderingForDelayedDescription`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableDarkInstreamCompactSurveyInLightMode`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableEngagementHeaderFocusableA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableFeedCompactSurvey`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableFeedCompactSurveyA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableFeedCompactSurveyColorSampling`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableFixAdAvatarMonogramFontSize`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableFixMiniAppAdCompanionBannerPopulator`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.shortsShelfModel.context.adsContext.experimentFlags.enableMinWindowHeightGateOnReelsAdFlexCard`
- … ほか 529 件 (全体は structure/ のJSONを参照)

</details>

<details><summary>骨組み: 基準だけ (230)</summary>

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
- … ほか 200 件 (全体は structure/ のJSONを参照)

</details>

### `IOS`

- 骨組み: このクライアントだけ 1581 / 基準だけ 230 / 型が違う 0
- このクライアントだけにある renderer: なし
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (1581)</summary>

- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.isSelected`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.location`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.clickTrackingParams`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.originalChipQuery`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.params`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.query`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.searchPageAccessPoint`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.style.styleType`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.text.runs[].text`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.trackingParams`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.trackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.identifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.uniqueLoggingIdentifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.accessibilityText`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.emlEnableCcBadge`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.enableFeedItemsTouchFeedback`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.iosEnableTweakedTitleWatchNext`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.useNewThumbnail`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuA11yLabel`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.clickTrackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.accessibility.accessibilityData.label`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.accessibility.accessibilityData.identifier.accessibilityIdType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.accessibility.accessibilityData.label`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.icon.iconType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.loggingDirectives.trackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.loggingDirectives.visibility.types`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.secondaryIcon.iconType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.serviceEndpoint.addToRemoteQueueEndpoint.videoId`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.serviceEndpoint.browseEndpoint.browseId`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.serviceEndpoint.browseEndpoint.canonicalBaseUrl`
- … ほか 1551 件 (全体は structure/ のJSONを参照)

</details>

<details><summary>骨組み: 基準だけ (230)</summary>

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
- … ほか 200 件 (全体は structure/ のJSONを参照)

</details>

### `GAPI_ANDROID`

- 骨組み: このクライアントだけ 1617 / 基準だけ 230 / 型が違う 0
- このクライアントだけにある renderer: `compactPlaylistRenderer` `compactRadioRenderer` `compactVideoRenderer`
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (1617)</summary>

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
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactPlaylistRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactRadioRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].compactVideoRenderer`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.identifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.uniqueLoggingIdentifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.disableShortsImageAdsTooltip`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableAdsUniversalEnvelopeLayoutA11yId`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableAiDisclosureForAdTextImageInnertube`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableCardifiedBasicImmersive`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableCarouselZeroWidthFallback`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableCohesiveSeleneSurveyWithOrganic`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableCompactSurveyA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableConditionalRenderingForDelayedDescription`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableConditionalRenderingForDelayedFeedAdExtension`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableDarkInstreamCompactSurveyInLightMode`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableEngagementHeaderFocusableA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFeedCompactSurvey`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFeedCompactSurveyA11yFix`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.cellDividerModel.context.adsContext.experimentFlags.enableFeedCompactSurveyColorSampling`
- … ほか 1587 件 (全体は structure/ のJSONを参照)

</details>

<details><summary>骨組み: 基準だけ (230)</summary>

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
- … ほか 200 件 (全体は structure/ のJSONを参照)

</details>

### `GAPI_IOS`

- 骨組み: このクライアントだけ 751 / 基準だけ 230 / 型が違う 0
- このクライアントだけにある renderer: なし
- 基準だけにある renderer: `lockupViewModel(LOCKUP_CONTENT_TYPE_PLAYLIST)` `shortsLockupViewModel` `videoRenderer`

<details><summary>骨組み: このクライアントだけ (751)</summary>

- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.isSelected`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.location`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.clickTrackingParams`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.originalChipQuery`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.params`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.query`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.navigationEndpoint.searchEndpoint.searchPageAccessPoint`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.style.styleType`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.text.runs[].text`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.chips[].chipCloudChipRenderer.trackingParams`
- `contents.sectionListRenderer.contents[].chipCloudRenderer.trackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.identifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.properties.identifierProperties.uniqueLoggingIdentifier`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.accessibilityText`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.emlEnableCcBadge`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.enableFeedItemsTouchFeedback`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.iosEnableTweakedTitleWatchNext`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.experiments.useNewThumbnail`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuA11yLabel`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.clickTrackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.accessibility.accessibilityData.label`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.accessibility.accessibilityData.identifier.accessibilityIdType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.accessibility.accessibilityData.label`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.icon.iconType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.loggingDirectives.trackingParams`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.loggingDirectives.visibility.types`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.secondaryIcon.iconType`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.serviceEndpoint.addToRemoteQueueEndpoint.videoId`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.serviceEndpoint.browseEndpoint.browseId`
- `contents.sectionListRenderer.contents[].itemSectionRenderer.contents[].elementRenderer.newElement.type.componentType.model.compactVideoModel.compactVideoData.menuOnTap.innertubeCommand.menuEndpoint.menu.menuRenderer.items[].menuConditionalServiceItemRenderer.serviceEndpoint.browseEndpoint.canonicalBaseUrl`
- … ほか 721 件 (全体は structure/ のJSONを参照)

</details>

<details><summary>骨組み: 基準だけ (230)</summary>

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
- … ほか 200 件 (全体は structure/ のJSONを参照)

</details>
