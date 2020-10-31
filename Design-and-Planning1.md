**Design and Planning**

**Project Name**: **Term’inator**

**Date**: 30/10/2020 Ver 1.0.0 - initial version

**Member**

- Jawoon Koo / 구자운 / [sualyer010@snu.ac.kr](mailto:sualyer010@snu.ac.kr) / koojaa
- Jaewoo Maeng / 맹재우 / [qwerty98765@snu.ac.kr](mailto:qwerty98765@snu.ac.kr) / qwerty98765
- Chanseok Song / 송찬석 / [chanseck@snu.ac.kr](mailto:chanseck@snu.ac.kr) / chanseck

- Seungwoo Jo / 조승우 / [sjosjo1204@gmail.com](mailto:sjosjo1204@gmail.com) / SPICYJO

**System Architecture**

- **MVC Pattern**

Term’inator is designed under the MVC pattern.

![img](https://lh3.googleusercontent.com/76v7nzxZqz425XH3ME0c64PhyAflTY4eJ7qg8JdeWXPWbaJ5M2MbZYukkz4fF0tWu9syHDO4n-khteq43qrX3J0GZpGPnfSree_rSXhxRRbxN_ni62E-QzWvD4lB8Tk2jr7ae5Gg)

The model is built with Django and the view is built with React.  They communicate with each other in JSON format through RESTful API.

- **Model**

The following diagram is a ER diagram (Entity Relationship diagram) for model design.

![img](https://lh6.googleusercontent.com/ED3h4jQaB7lsGCsHIArm211IM9UdPU7zig_GHtSM6iYxA-sewnd5u8jBnnvXBpLNtyE1H_VCWYx3lN0yd7BYwdFUsB-KR3DJqnFFcKKTOh-TTpECI98tOoLD_KabpDU0jcsqNImA)

Rectangles represent entity sets and ovals represent relationship sets. The numbers on the line represent cardinality constraints. Entity attributes are specified inside the entity rectangle. The underlined attribute indicates primary key.

Note that the service restricts every user to have only one wordbook. The restriction is to make UI/UX more intuitive.

The following diagram is a relation schema diagram based on ER diagram. This also serves as a blueprint of Django models of the service. 

**![img](https://lh3.googleusercontent.com/z1BSJsPjxm_QOhRt34ciwCudbI1R8uT5djNP5Gib73LqFx6lSSb8r1uRyp2rLaE3rK_PmcQpvqOY7XGg7er1UGdq74rtNpJkgEEEHUDoQBV5YmqrVWFyXjrxUkyaWp-KVcC0zEXB)**

Rectangles represent relation schemas. Schema attributes are specified inside the relation rectangle. The underlined attribute indicates primary key. Arrows represent foreign key constraints. 

- **View**

![img](https://lh3.googleusercontent.com/VNjy3LdPTgtLbmY7NaqycF6gSUn2akbblM4Jg-qeCx21AcdVvIlFCKv8dJL0oZce9OCiDJFGgMD5FfgtS8TNbXf86ybGhnVWAtDRsY83NfwK_veeCaDnvYliOssKvA-MPuIxgdC_)

![img](https://lh5.googleusercontent.com/DE2OU0RLIi19llcC58Xmq4t2JsgI6VeGdlu6luA04tB84J9KVoZuDM2fN3sm84yC0OahwJCEF7oi5o1XPCQrYMQ_ea5tqMSSYESZgLpkMntfaRsmVxaweEEJRXPigE7ZZUZVEZOI)

1. Sign in page (`/signin`)

   - Sign in to the service

   - Get `email`, `password` as user inputs

   - User who has not signed in should be redirected to this page

2. Sign up page (`/signup`)

   - Sign up a new user

   - Get `email`, `username`, `password` as user inputs

3. Main page (`/`)

   - User can choose a action : Article, Stats, Review Test, Word List

   - If user chooses the action, redirects user to corresponding page

4. Article view page (`/article/:id`)

   - Show recommended article to the user

   - Provide an article quiz aside the article

   - If the user completes reading, redirects user to article result page

5. Article result page (`/article/:id/result`)

   - Show words from the article

   - If user clicks the add button, add words to the wordbook

6. Word list page (`/wordbook`)

   - User can manage his/her wordbook.

   - Show the phrase [s]he learned the word from

   - If user clicks the delete button, delete words from the wordbook

7. Test page (`/test/:id`)

   - Provide test (can be either review test or level test)

   - If the user completes the test, record test results and redirect to test result page

8. Test result page (`/test/:id/result`)

   - Show test result of the user

   - Visualize test result with graph

9. Settings page (`/settings`)

   - Manage settings and preferences of the user

10. Statistics page (`/stats`)

    - Show the statistics of the user

    - Visualize progress of the user with graph

    - Provide leaderboard to make the service more fun

- **Controller**

**![img](https://lh6.googleusercontent.com/S7KCrBDNb2SaKuZNM2GDAK_8eA2gc_axYarX9K6qtTVdfHiljaigQdzNWYqFvbSvMnqBlnwVyi17CwT1zv6f2XDznXUTXvKTIQ-fglhQhowF4ZGNw4tiQp7_UZHVXRSIEDk6A526)**

The view part (frontend) and the model part (backend) communicate via RESTful api. Left-to-right arrow represents HTTP request from view and right-to-left arrow represents HTTP response with data from model. The API that the controller uses to transfer JSON data is specified on each arrow.

**Design Details**

- **Frontend Design**
  - **Frontend Components**

Frontend components/subcomponents/services are shown below. The boxes contain attributes and methods.

![img](https://lh6.googleusercontent.com/Vvxho7gH9nE9DgxdX0Vcj7_dHvximUAPanIds4iRqGR12x1w-ouNYPZMj066nCWyZhgM6CLMJ05BY2CSwkJSn72zAixHc0J5DAE9YVQAiRiecjMe-sbQFtEFnZd7peq9B8j3Qu7p)

- - **Frontend Algorithms**

**Components**

1. login

   - onLogin(username: string, password: string): Call backend api signin. If accepted, redirect to landing. If rejected, alert the user. If it is the first time the user has logged in, redirect to test_page(level).

   - onClickNewButton(): Redirect to register.

2. register

   - onClickSubmitRegisterButton(username: string, password: string): Call backend api signup. If accepted, redirect to login. If rejected, alert the user.

3. landing

   - onClickArticlePageButton(): Redirect to article.

   - onClickStatsPageButton(): Redirect to statistics.

   - onClickWordListPageButton(): Redirect to word_list.

   - onClickReviewTestButton(): Redirect to test_page(review).

   - onClickSettingsButton(): Redirect to settings.

4. article

   - onClickHightLight(value: string): Show the article quiz about the highlight at the right side box of the article page.

   - onClickPassButton(): Call backend api recommend. Show the new recommended article.

   - onClickSubmitButton(): Redirect to article_result.

5. settings

   - onClickSelectSetting(setting: string): Set the setting clicked setting to appropriate.

6. article_result

   - onClickConfirmButton: Redirect to landing.

7. test_page

   - onClickPrev(): Show the previous question.

   - onClickNext(): Show the next question. If it was the last problem, redirect to test_result.

8. test_result

   - onClickConfirmResultButton(): Redirect to landing.

9. word_list

   - onClickDeleteWordButton(id: number): Delete the selected word from word list.

   - onClickReviewTestButton(): Redirect to test_page.

10. statistics

    - onClickBackButton(): Redirect to landing page.

**Subcomponents**

1. logo
   - onClickLogo(): Redirect to landing.

**Services**

1. article_service

   - recommend_article() -> Promise<string>: Call backend api recommend.

   - choose_highlight(article: string) -> Promise<string>: Get the selected phrases in article.

   - score_article_quiz(answers: number[]) -> Promise<number>: Call the scoring api and adjust the user level accordingly.

2. test_service

   - make test() -> Promise<string[]>: Make a test with the data given about the user.

   - score_test(answers: number[]) -> Promise<number>: Call the scoring api and adjust the user level accordingly.

3. user_service

   - register(username: string, password: string) -> Promise<boolean>: Call backend api signup.

   - login(username: string, password: string) -> Promise<boolean>: Call backend api signin.

   - logout() -> Promise<boolean>: Call backend api signout.

   - change_setting(setting number: number) -> Promise<boolean>: Change the chosen setting accordingly.
   - get_user_by_id(userId: number) -> Promise<User>: Call backend api and return user.
   - delete_word_from_list(word: string) -> Promise<boolean>: Call backend api and delete word.
   - add_word_to_list(word: string) -> Promise<boolean>: Call backend api and add word.

   

- - **Frontend Relations**

**![img](https://lh3.googleusercontent.com/8oGILzx6u1sy3N4vHS4EYaFPJB23Y8E587ZVjfBlkSiAWuR_4bJ5V0r0-7SRJt8cjwtdFqAf5bxkhU84i3GYDl7FSpKTQmwgXLa-52TEKJ9lxAB0mlGRBJW8c9FV4BXjGi-Th0qX)**

Below shows relations between services and components

![img](https://lh6.googleusercontent.com/oBsf-5pKT5gkFZXXODYxPXTM3G6DLnHLJ_JA8djCY_WlVhc6jpcchAWZ2ceN8Vo0L3RiHJpJuTd0i18_4m11Iuidhc-fOU6DcCG0FMdt78jkaHu8KNpQz_Eilxs0Ss7FZVvExke3)

- **Backend Design**

Backend serves as a bridge between models and frontend components using RESTful API. Please note that URI for RESTful API starts with `/api`.

Detailed specifications of RESTful APIs are as following:

| **Model**                 | **API**                     | **GET**             | **POST**        | **PUT**     | **DELETE**     |
| ------------------------- | --------------------------- | ------------------- | --------------- | ----------- | -------------- |
|                           | /token                      | Get CSRF token      | X               | X           | X              |
| User                      | /accounts/signup            | X                   | Create new user | X           | X              |
| /accounts/signin          | X                           | Log in              | X               | X           |                |
| /accounts/signout         | Log out                     | X                   | X               | X           |                |
| Wordbook                  | /wordbook                   | Get wordbook        | Add new words   | X           | Reset wordbook |
| /wordbook/:id             | X                           | X                   | X               | Delete word |                |
| /wordbook/test            | Get question words          | Post answers        | X               | Cancel test |                |
| Article                   | /articles/recommend         | Get recommendations | X               | X           | X              |
| /articles/:id             | Get article                 | X                   | X               | X           |                |
| /articles/:id/quiz        | Get question words          | Post answers        | X               | Cancel test |                |
| TestHistoryArticleHistory | /history                    | Get all history     | X               | X           | Reset history  |
| /history/reviewtest       | Get history of review test  | X                   | X               | X           |                |
| /history/leveltest        | Get history of level test   | X                   | X               | X           |                |
| /history/articletest      | Get history of article test | X                   | X               | X           |                |
| /history/stats            | Get statistics              | X                   | X               | X           |                |

 



**Implementation Plan**

We decide to allocate features according to load and dependency. Our service’s core feature is three, reading articles, managing word list and testing based on that list. So, it is reasonable for one person to be in charge of one feature.

The dependency between core features is also an important part of development. Articles and sentences should be shown perfectly in order to add words to word list, and without word list feature it is difficult to develop the test feature. Therefore prototype development should be preceded, and it is our first priority before mid presentation.

![img](https://lh3.googleusercontent.com/xXcZoDQhGTwltO8jVZm8PSRoEqTv0Au02RFIHUK9sdYwsSoxslwVod3Uu8sL7l2vBk677o4Vyd5NMvNhLqd5yt1Q065P3t_Pd_9QpxaxEtT0DyCM7ZueLkil_1AfNGk766NiEsNE)

The table shows the division of loads among team members. Difficulty is scored 1 to 5 and work is distributed as equally as possible based on it.

| **Page**       | **Feature**                       | **Difficulty** | **Time****(hour)** | **Person**     | **Note**                       |
| -------------- | --------------------------------- | -------------- | ------------------ | -------------- | ------------------------------ |
| register       | Make new account                  | 1              | 1                  | 구자운         | CAPTCHA API                    |
| login          | Login and go to landing page      | 2              | 2                  | 구자운         |                                |
| main           | Go to other pages                 | 1              | 2                  | 구자운         |                                |
| article        | See an article                    | 4              | 6                  | 조승우, 구자운 | Recommend proper article       |
| article        | Click an phrase and Solve a quiz  | 4              | 6                  | 조승우, 맹재우 | check phase solved or unsolved |
| article        | Add words to word list            | 3              | 4                  | 조승우         |                                |
| article_result | See result and Go to landing page | 2              | 3                  | 맹재우         |                                |
| test           | See questions and Solve them      | 4              | 6                  | 맹재우         | include first level test       |
| test_result    | See result and go to landing page | 2              | 3                  | 맹재우         |                                |
| word list      | See word list and Go to test page | 3              | 4                  | 송찬석         |                                |
| word list      | Delete words                      | 3              | 2                  | 송찬석         |                                |
| statistics     | See the statistic                 | 3              | 3                  | 송찬석         |                                |
| setting        | See and Change setting            | 2              | 1                  | 구자운         |                                |

**Testing Plan**

- Unit Testing

React: Jest, Enzyme

Django: python unittest

- Functional Testing

React: Jest, Enzyme

Django: python unittest

- Acceptance & Integration Testing

Acceptance testing: Cucumber

Integration testing: Travis CI

**Glossary**

- Wordbook: A word list that the user studies. Note that entries of the wordbook are phrases.
- Phrase: A phrase(could be a sentence) that contains a word that the user wants to study. It provides contexts of the word to the user so that the user can easily learn the word.

**Revision History**

- Rev. 1.00. 2020-10-30

- - initial version