---
title: Using the Semantic Kernel Bing text search (Preview)
description: Contains information on how to use a Semantic Kernel Text Search with Bing.
author: sdgilley
ms.topic: article
ms.author: sgilley
ms.date: 12/15/2026
ms.service: semantic-kernel
---
# Using the Bing Text Search (Preview)

> [!IMPORTANT]
> The Bing Search APIs were [retired on August 11, 2025](/lifecycle/announcements/bing-search-api-retirement), and new Bing Search API keys aren't available, so `BingTextSearch` no longer works. For grounding with web data from Microsoft, use [Microsoft Web IQ](/web-iq/), which has a [.NET SDK](/web-iq/integrations/sdk).

> [!WARNING]
> The Semantic Kernel Text Search functionality is in preview, and improvements that require breaking changes may still occur in limited circumstances before release.

## Overview

The Bing Text Search implementation uses the [Bing Web Search API](https://www.microsoft.com/bing/apis/bing-web-search-api) to retrieve search results. You must provide your own Bing Search Api Key to use this component.

## Limitations

| Feature Area                      | Support                                                                               |
|-----------------------------------|---------------------------------------------------------------------------------------|
| Search API                        | [Bing Web Search API](https://www.microsoft.com/bing/apis/bing-web-search-api) only.  |
| Supported filter clauses          | Only "equal to" filter clauses are supported.                                         |
| Supported filter keys             | The [responseFilter](/bing/search-apis/bing-web-search/reference/query-parameters#responsefilter) query parameter and [advanced search keywords](https://support.microsoft.com/topic/advanced-search-keywords-ea595928-5d63-4a0b-9c6b-0b769865e78a) are supported. |

> [!TIP]
> Follow this link for more information on how to [filter the answers that Bing returns](/bing/search-apis/bing-web-search/filter-answers#getting-results-from-a-specific-site).
> Follow this link for more information on using [advanced search keywords](https://support.microsoft.com/topic/advanced-search-keywords-ea595928-5d63-4a0b-9c6b-0b769865e78a)

## Next steps
The following sections of the documentation show you how to:

1. Create a [plugin](../text-search-plugins.md) and use it for Retrieval Augmented Generation (RAG).
2. Use text search together with [function calling](../text-search-function-calling.md).
3. Learn more about using [vector stores](../text-search-vector-stores.md) for text search.

> [!div class="nextstepaction"]
> [Text Search Abstractions](../text-search-abstractions.md)
> [Text Search Plugins](../text-search-plugins.md)
> [Text Search Function Calling](../text-search-function-calling.md)
> [Text Search with Vector Stores](../text-search-vector-stores.md)
