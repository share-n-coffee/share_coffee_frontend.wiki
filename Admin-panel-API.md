### API

- [ ] (1) Просмотр списка всех пользователей  
       макет: https://cbtatg.axshare.com/#p=admin_main  
       ADMIN PANEL / Users

        вариант 1👎: загрузить всех пользователей со всеми полями (все 5000+ пользователей), нужные поля выбирать, сортировать и показывать на фронтэнде (страницами по n-пользователей? весь список сразу? 👎)

        API: GET all Users { DONE }

        вариант 2: задавать требуемые поля и количество пользователей в запросе:


        getAllUsers(userName/firstName [в чём разница? что показывать на фронтэнде?],
                    department,
                    created,
                    banned,
                    _id/telegramUserId? [что выбрать? что если кроме телеграма будут ещё способы авторизации?]
                    sorted_by_field?,
                    maxResults? = кол-во пользователей
                    from? начиная с n-пользователя
                    )

        при сортировании по колонкам/переходе на новую страницу — делать новый запрос

        подгружать заранее следующие n-запросов

- [ ] (2) Возможность создавать группы для пользователей отдел/департамент/группу (эту группу пользователь выбирает у себя на странице единоразово)  
       макет: https://cbtatg.axshare.com/#p=admin_main  
       ADMIN PANEL / Teams

      newDepartment(title, description)

      API: POST POST new Department { DONE }

* [ ] (3) Возможность бана пользователей (на всегда - либо временно)  
       макет: https://cbtatg.axshare.com/#p=admin_main  
       ADMIN PANEL / Teams

        banUser(userId, тип?, время?)

        unbanUser(userId)

        API: { TODO }

- [ ] (4) Возможность менять отдел/департамент/группу для каждого пользователя  
       макет: отсутствует  
       ADMIN PANEL / Users ?

       setUserDepartment(userId, departmentId)

       API: PUT set department to user { DONE }

* [ ] (5) Страница с историей активности пользователя  
       макет: отсутствует

  - [ ] (5.1) На какие и когда события откликнулся
  - [ ] (5.2) Какие и когда события посетил
  - [ ] (5.3) Какие и когда были баны
  - [ ] (5.4) Фильтры по данным активности (даты, баны, посещенные события, отвергнутые события)


        getUserActivitiesLog(userId)

        fields (with date): баны, посещенные события, отвергнутые события

        API: { TODO ? }
        GET single user by "telegram_id"
            ...
            "logs" : {
                "subscribedEvents" : [],
                "visitedEvents" : [],
                "invitedEvents" : [],
                "bans" : []
            },

        - выводить одним списком? (events*3+bans)
        - выводить каждый список отдельно, например, в табе?

        с текущим api придётся делать несколько запросов —
        на пользователя, на events, на bans; сформировать весь объект на бэкэнде?

- [ ] (6) Управление событиями, список событий со статусами

  - [ ] (6.1) Создание события
  - [ ] (6.2) Задание периодичности
  - [ ] (6.3) Возможность задавать место проведения события на карте
  - [ ] (6.4) Добавить WYSIWYG-редактор для описания события. Например, editorjs.io  
         макет: https://cbtatg.axshare.com/#p=topic__edit_  
         Platform Front-end / Description

        createTopic(*fields) [в задании есть создание события, но нет кнопки в макете]

        fields:
            title
            description
            location
                x, y
            place?
            time?
            regularity?

        API: { TODO }

        updateTopic(topicId, *fields) ? [в задании про изменение события ничего нет; в макете есть кнопка Edit]
        API: { TODO ? }

* [ ] (7) Детали события

  - [ ] (7.1) Список участников
  - [ ] (7.2) Расписание встреч на событие
  - [ ] (7.3) Расписание на подписки  
         макет: [https://cbtatg.axshare.com/#p=topic\__edit_](https://cbtatg.axshare.com/#p=topic__edit_)  
         Platform Front-end / Upcoming events
          
         getUpcomingEvents(topicId)
        API: { TODO ? }

        getEventInfo(eventId) ?
        getEventParticipants(eventId) ?
        getUserInfo(userId) ?


        [почему в макете Participants=5?]

- [ ] (8) Предусмотреть возможность авторизации админа через telegram. То есть любому пользователю может быть выставлен флаг админа и он сможет логинясь через telegram видеть админку.
- [ ] (9) 404
- [ ] (10) логирование
