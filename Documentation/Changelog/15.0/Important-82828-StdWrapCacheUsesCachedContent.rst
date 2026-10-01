..  include:: /Includes.rst.txt

..  _important-82828-1797951900:

=====================================================
Important: #82828 - stdWrap.cache uses cached content
=====================================================

See :issue:`82828`

Description
===========

Since TYPO3 v7, content read by :typoscript:`stdWrap.cache` has been processed
again by all other :typoscript:`stdWrap` properties, and has been stored again
afterwards. Properties like :typoscript:`data` or :typoscript:`override`
replaced the cached content, while properties like :typoscript:`wrap` were
applied once more with every rendering.

Cached content is now used as it is. Only properties evaluated after the content
has been stored, such as :typoscript:`debug`, and
:typoscript:`addPageCacheTags` are still executed. This also means that listeners
to the following events are not called for cached content:

*   :php:`\TYPO3\CMS\Frontend\ContentObject\Event\AfterStdWrapFunctionsInitializedEvent`
*   :php:`\TYPO3\CMS\Frontend\ContentObject\Event\BeforeStdWrapFunctionsExecutedEvent`
*   :php:`\TYPO3\CMS\Frontend\ContentObject\Event\BeforeStdWrapContentStoredInCacheEvent`

Content containing uncached parts, such as :typoscript:`USER_INT`,
:typoscript:`COA_INT` or :typoscript:`postUserFuncInt`, is not stored by
:typoscript:`stdWrap.cache`, since these parts have to be rendered for each page.

As :typoscript:`stdWrap.cache` takes effect now, check existing usages:

*   :typoscript:`cache.key` has to be different for all variants of the content,
    for instance per page, language, frontend user group or request parameter.
    Otherwise, the first variant rendered is used for all of them.
*   :typoscript:`if`, :typoscript:`required` and :typoscript:`fieldRequired` are
    not evaluated for cached content. If their result varies, it has to be
    reflected in :typoscript:`cache.key` as well.
*   Content depending on the current user, such as a name, must not be cached
    with a key shared by other users, since it would be delivered to them. Use
    :typoscript:`USER_INT` or :typoscript:`COA_INT` for such content instead.
*   Content is now renewed when :typoscript:`cache.lifetime` has passed or one
    of :typoscript:`cache.tags` is flushed, and no longer with every rendering.
*   Objects nested in cached content are not rendered again. Assets, page cache
    tags and shorter cache lifetimes they would add are missing on other pages.
    Load such assets independently of the cached content, and consider the tags
    and lifetimes in :typoscript:`cache.tags` and :typoscript:`cache.lifetime`.

..  index:: Frontend, TypoScript, ext:frontend
