# Pourquoi faire le choix d'une architecture en microservices ?
> Cette page est temporaire et sera déplacée à un autre endroit du projet @generation-s

Historiquement, [le site de Génération·s](https://www.generation-s.fr) a été développé par une équipe de militant fonctionnant en vase quasi-clos en se reposant dans ce qu'on appelle un _monolithe_ dans le jargon du développement informatique.

Ce document a pour but d'expliquer pourquoi l'équipe G·Numérique a décidé d'effectuer une transition vers une autre architecture logicielle dite _en microservices_

## Un peu de contexte : qu'est-ce qu'un monolithe ?
Un _monolithe_ désigne avant tout une architecture logicielle, c'est-à-dire un plan de construction qui n'est pas pas pour une maison mais un logiciel informatique, où tout est intégré : la gestion des données des adhérents, des comités, des articles, la connexion aux bases de données, l'autorisation d'accès aux ressources numériques, ainsi que le design de la page web en elle-même vivent au sein d'un seul et même projet.

Ce concept est particulièrement efficace lorsqu'on lance un prototype ou un petit projet informatique. Cependant, lorsque le projet grossit, il devient difficile de le faire évoluer rapidement, car une petite modification d'un composant du logiciel peut totalement anéantir un autre composant de l'application, l'a rendant donc inopérante jusqu'à ce que les deux composants cohabitent.

C'est ce cas qui s'est présenté à l'équipe Numérique qui a dû mal à suivre les demandes changeantes du pôle Communication et du pôle Développement : l'architecture actuelle du site web ne répond plus à nos besoins.

## Microservices : une solution miracle ?
A l'opposé d'une architecture dite _monolithique_, l'architecture en microservices tant à atomiser une application. C'est-à-dire qu'elle prône la création de petites applications, qui vont dépendre des données de l'une de l'autre, qui vont chacune s'occuper d'une tâche.

Dans le cas du site de Génération·s, on aura un microservice qui va gérer les utilisateurs et les comités, un autre qui va gérer les articles des comités, communiqués de presse, un service qui va uniquement servir l'interface graphique, etc...

L'avantage de cette architecture est que vu que les services sont indépendants, ils peuvent facilement évoluer sans qu'ils n'ai un impact trop important sur l'ensemble de l'application. Dans le contexte des besoins des fois très disparates de la Communication et du Développement, c'est ce type d'architecture qui nous semble convenir le mieux aux besoins de Génération·s.

Cependant, il n'y a jamais de solution miracle en informatique. C'est aussi contreproductif que de dire qu'il n'y a qu'une seule façon de faire tourner un pays ou une économie. Dans le cadre des microservices, il faudra s'assurer que les données soient correctement synchronisées pour éviter tout problème dans l'application.

## Une occasion de nous ouvrir aux militants
Pour le comité Numérique, c'est aussi l'occasion de s'ouvrir aux militants du mouvement. En effet, notre fonctionnement en vase clos a clairement atteint ses limites depuis le fait que nous sommes maintenant très peu à maintenir le site, et donc pouvoir le faire évoluer.

Lancer une application en microservice est donc un moyen de repartir sur des bases saines afin de pouvoir supporter plus sereinement les besoins du mouvement, et de miser sur l'_open source_ qui, nous l'espérons, permettra à des militants de participer plus facilement au projet numérique de notre mouvement.