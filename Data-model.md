##  a. Нереляционная модель данных (для вашей СУБД)

### **I. Графическое представление**

![](https://pp.userapi.com/c830609/v830609232/f5e6/0SDAkFtZ16Q.jpg)

### **II. Описание назначений коллекций, типов данных и сущностей**

Ноды: _вершины графа (Long);_

Связи: _рёбра графа (String);_

Свойства ноды: _id(int); name(String); vkId(int); avatar(String)_

Свойства связи: _некоторое поле FRIEND (создаёт связь с другом) и TAKES_PART_IN (создаёт связь с группой)_

### **III. Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить)**

NpSp+NgSg+NrSr,

где Np, Ng, Nr - кол-во людей, вершин-групп и рёбер соответственно,

Sp, Sg, Sr - удельный объём памяти для одной вершины с label:Person, label:Group и ребра соответственно;

### **IV. Запросы к модели, с помощью которых реализуются сценарии использования**

MATCH (g:Group), (g)-[r]-(p2:Person), (p:Person) WHERE NOT (g)-[:TAKES_PART_IN]-(p) AND p.vkId = {0} RETURN g as group, COLLECT(p2) as friends, COUNT(r) AS rating ORDER BY rating DESC LIMIT {1};

MATCH (g:Group), (g)-[r]-(p3:Person), (p:Person) WHERE NOT (g)-[:TAKES_PART_IN]-(p) and p.vkId = {0} WITH g, p3 MATCH (p1:Person)-[:TAKES_PART_IN]-(g1:Group)-[:TAKES_PART_IN]-(p3) WHERE p1.vkId = {0} " + "WITH g, p3, COUNT(g1) as weight RETURN g as group, COLLECT(p3) as friends, SUM(weight) as rating ORDER BY rating DESC LIMIT {1};

## b. Реляционная модель данных

### **I. Графическое представление**

![](https://pp.userapi.com/c840331/v840331465/333f7/HzA3F-HFNY8.jpg) 
![](https://pp.userapi.com/c824700/v824700232/53f8a/5NDbfLeVKFM.jpg)
![](https://pp.userapi.com/c824700/v824700232/53f91/zqcZK-DrijY.jpg)
![](https://pp.userapi.com/c824700/v824700232/53f98/nR9LWPyRu48.jpg)

### **II. Описание назначений коллекций, типов данных и сущностей**

id (Long)

name (String)

vkId (String)

friend_Id (Long)

id_Group (Long)

avatar (String)

Photo (String)

### **III. Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить)**

NpSp+NgSg+Nf*Sf+NtSt,

где Np, Ng, Nf, Nt - кол-во людей, вершин-групп, друзей и групп соответственно,

Sp, Sg, Sf, St - удельный объём памяти для одной вершины с label:Person, label:Group, label:FRIEND и label:TAKES_PART_IN соответственно;

### **IV. Запросы к модели, с помощью которых реализуются сценарии использования**

# c. Сравнение моделей
### **I. Удельный объем информации - где данные занимают больший объем при прочих равных**
В SQL модели данные занимают больший объем памяти для одного и того же графа;

### II. Запросы по отдельным юзкейсам:
A. Количество запросов для совершения юзкейсов

Для NoSQL требуется 2 запроса;

B. Количество задействованных коллекций (если есть)

Коллекции не использовались;

C. Сложность запроса

SQL запрос сложнее и более громоздкий;

### III. Вывод - что лучше, SQL или NoSQL модель
NoSQL модель лучше;