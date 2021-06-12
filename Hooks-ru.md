- [autocomplete-domain.js](#autocomplete-domainjs)
- [bookmarks-button.js](#bookmarks-buttonjs)
- [cookiepassword-highlight.css](#cookiepassword-highlightcss)
- [create-tab-with-middle-click.css](#create-tab-with-middle-clickcss)
- [ctrl-middleclick-reset-zoom.js](#ctrl-middleclick-reset-zoomjs)
- [dev-dumpVivaldi.js](#dev-dumpVivaldijs)
- [disable-VB-25302.js](#disable-VB-25302js)
- [download-tab.js](#download-tabjs)
- [fix-graveaccent-hotkey.js](#fix-graveaccent-hotkeyjs)
- [focused-window-title-color.css](#focused-window-title-colorcss)
- [go-button.js](#go-buttonjs)
- [jdhooks-startup-settings.js](#jdhooks-startup-settingsjs)
- [loading.js](#loadingjs)
- [move-window-buttons-maximized.js](#move-window-buttons-maximizedjs)
- [multiline-tabs.css](#multiline-tabscss)
- [newtab-middleclick-pasteandgo.js](#newtab-middleclick-pasteandgojs)
- [panel-floating-toggle.js](#panel-floating-togglejs)
- [panel-right-toggle-button.js](#panel-right-toggle-buttonjs)
- [progress-contrast.js](#progress-contrastjs)
- [qc-close-tab.js](#qc-close-tabjs)
- [small-vert-pinned-tabs.js](#small-vert-pinned-tabsjs)
- [speeddial-downloads.js](#speeddial-downloadsjs)
- [speeddial-shortcuts.js](#speeddial-shortcutsjs)
- [speeddial-spacing.js](#speeddial-spacingjs)
- [statusbar-at-the-top.css](#statusbar-at-the-topcss)
- [tab-scroll-to-top.js](#tab-scroll-to-topjs)
- [tab-size.js](#tab-sizejs)
- [tabspacing.css](#tabspacingcss)
- [tabstrip-dragndrop-text.js](#tabstrip-dragndrop-textjs)
- [treeview-spacing.js](#treeview-spacingjs)
- [unicode-url.js](#unicode-urljs)
- [window-panel-tab-switched-actions.js](#window-panel-tab-switched-actionsjs)
- [zoom-control-wheel.js](#zoom-control-wheeljs)
# autocomplete-domain.js
Автоподстановка в адресной строке предлагает сначала домен

![autocomplete-domain.js.png](images/hooks/autocomplete-domain.js.png)

# bookmarks-button.js
Меню закладок под специальной кнопкой перед полем ввода адреса либо, в зависимости от настроек, по правой кнопке на иконке закладок в поле адреса.

Специальная кнопка (Separate button) прячется при классическом виде главного меню.

![bookmarks-button.js.png](images/hooks/bookmarks-button.js.png)

# cookiepassword-highlight.css
Подсветка списка куков более удобная для удаления

![cookiepassword-highlight.css.png](images/hooks/cookiepassword-highlight.css.png)

# create-tab-with-middle-click.css
Среднеклик по свободному месту на панели вкладок создаёт новую вкладку

# ctrl-middleclick-reset-zoom.js
Ctrl+среднеклик по странице для сброса масштаба

# dev-dumpVivaldi.js
Для разработчиков. См. [Howto-dev](Howto-dev-ru#modules)

# disable-VB-25302.js
Отключение автоподстановки выделенного текста в поиск по странице (фича - VB-25302)

![disable-VB-25302.js.png](images/hooks/disable-VB-25302.js.png)

# download-tab.js
При загрузке открывать вместо панели вкладку загрузок. Зависит от опции "Открывать панель загрузок автоматически".

![download-tab.js.png](images/hooks/download-tab.js.png)

# fix-graveaccent-hotkey.js
Позволяет использовать кнопку `` `/~`` в настройках горячих клавиш

# focused-window-title-color.css
Разные цвета заголовка для активного/фонового окна

![focused-window-title-color.css.png](images/hooks/focused-window-title-color.css.png)

# go-button.js
Кнопки для перехода по ссылке и поиска с помощью мыши

![go-button.js.png](images/hooks/go-button.js.png)

# jdhooks-startup-settings.js
Включение/отключение загрузки хуков в настройках. Изменения срабатывают при следующей загрузке браузера.

![jdhooks-startup-settings.js.png](images/hooks/jdhooks-startup-settings.js.png)

# loading.js
Чиним индикацию прогресса загрузки вкладок (например задержки перед показом прогресса)

# move-window-buttons-maximized.js
Если табы не сверху, у развёрнутого окна убирает строку заголовка, перемещает кнопки в адресную строку

![move-window-buttons-maximized.js.png](images/hooks/move-window-buttons-maximized.js.png)

# multiline-tabs.css
Многострочные табы. Лучше разместить панель вкладок внизу.

![multiline-tabs.css.png](images/hooks/multiline-tabs.css.png)

# newtab-middleclick-pasteandgo.js
Среднеклик по кнопке "+" открывает в новой вкладке адрес/поиск из буфера обмена

# panel-floating-toggle.js
Кнопка переключения опции "Плавающая панель" на боковой панели

![panel-floating-toggle.js.png](images/hooks/panel-floating-toggle.js.png)

# panel-right-toggle-button.js
Если боковая панель справа, кнопка включения её тоже справа

![panel-right-toggle-button.js.png](images/hooks/panel-right-toggle-button.js.png)

# progress-contrast.js
Если цвета берутся со страницы, прогресс иногда сливается с фоном. Чиним.

# qc-close-tab.js
В QuickCommands (F2) возле табов крестик для закрытия. Также работает Shift+Delete.

![qc-close-tab.js.png](images/hooks/qc-close-tab.js.png)

# small-vert-pinned-tabs.js
Компактное отображение закреплённых вкладок в вертикальных режимах панели вкладок.

![small-vert-pinned-tabs.js.png](images/hooks/small-vert-pinned-tabs.js.png)

# speeddial-downloads.js
Секция "Загрузки" на экспресс-панели

![speeddial-downloads.js.png](images/hooks/speeddial-downloads.js.png)

# speeddial-shortcuts.js
Открытие одного из первых 9 элементов экспресс-панели по горячим клавишам

![speeddial-shortcuts.js.png](images/hooks/speeddial-shortcuts.js.png)

# speeddial-spacing.js
Настраиваемые размеры и отступы элементов экспресс-панели

![speeddial-spacing.js.png](images/hooks/speeddial-spacing.js.png)

# statusbar-at-the-top.css
Перемещает статусбар наверх

![statusbar-at-the-top.css.png](images/hooks/statusbar-at-the-top.css.png)

# tab-scroll-to-top.js
Клик по активному табу для перемотки в начало страницы. Повторный клик для возврата. Отключите опцию "Сворачивать активную".

# tab-size.js
Настройка размеров вкладок. Несовместим с [multiline-tabs.css](#multiline-tabscss)

![tab-size.js.png](images/hooks/tab-size.js.png)

# tabspacing.css
Убирает лишние отступы у табов в режимах, где они не нужны (native, табы снизу)

# tabstrip-dragndrop-text.js
Перетащить текст на панель вкладок для поиска

# treeview-spacing.js
Настройка высоты списков/деревьев

![treeview-spacing.js.png](images/hooks/treeview-spacing.js.png)

# unicode-url.js
Декодирование национальных (кириллических) доменов

![unicode-url.js.png](images/hooks/unicode-url.js.png)

# window-panel-tab-switched-actions.js
Действия в боковой панели окон при переключении активной вкладки:
- автоматическое раскрытие группы, в которой находится выбранная вкладка
- автоматическое выделение выбранной вкладки

Настраиваемо.

# zoom-control-wheel.js
Колесо и среднеклик над элементами управления масштабом меняет/сбрасывает масштаб

