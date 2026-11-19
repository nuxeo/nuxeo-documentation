---
"ft:title": "Comment interagir avec un ticket"
"ft:originId": "nuxeo_connect_comment-interagir-avec-un-ticket_index"
---
<!-- source: connect\comment-interagir-avec-un-ticket\index.html -->

Voici une représentation simplifiée du workflow de traitement d'un ticket :

<img src="../images/workflow_fr.png" alt="image" width="400">

Tout au long du traitement du ticket, celui-ci sera assigné à une personne de Nuxeo, en charge de fournir les réponses.

## État Ouvert

Il s'agit de l'état initial du ticket. Cela indique à l'équipe de Support qu'elle doit prendre en charge le ticket. A partir de cet état, plusieurs actions sont possibles, qui vont amener le ticket dans un nouvel état.

Après une première analyse, l'équipe de Support va passer le ticket dans l'un des états suivants :

- **En cours**, indiquant que le problème remonté est reproduit et que le ticket est en cours de traitement ;
- **Acknowledged**, pour indiquer que le problème a bien été constaté, que tous les éléments nécessaires au traitement sont présents et signaler que la résolution aura lieu ultérieurement (escalade) ;
- **En attente de feedback**, quand le support a posé des questions complémentaires pour mieux comprendre les questions ou problèmes remontés ;
- **Résolu**, quand le support fournit une réponse considérée comme satisfaisante.

## État En attente de feedback

Cet état indique que l'équipe de Support est en attente d'une action de votre part, suite aux questions qui ont été posées :

- Si vous fournissez toutes les réponses aux questions posées par l'équipe de Support, vous devez activer le bouton "Give Feedback" (seulement visible dans l'état "Feedback required") pour que le ticket retourne sous la surveillance du support ;
- Si vous ne fournissez qu'une réponse partielle ou bien si vous indiquez que vous allez continuer votre investigation, le ticket doit rester dans l'état "En attente de feedback" jusqu'à la fourniture de tous les éléments nécessaires à la poursuite du traitement ;
- Dernier cas, il se peut que les questions du support vous aiguille vers une solution : dans ce cas, vous devez directement fermer le ticket avec un commentaire.

Comme conclusion, ne pas activer le bouton "Give Feedback" tant que tous les éléments de réponse n'ont pas été fournis.

## État Résolu

Quand le Support a répondu à la question initialement posée ou fourni une correction pour une anomalie, il marque le ticket comme résolu. C'est alors au client d'intervenir :

- Si la réponse fournie n'est pas satisfaisante ou ne corrige pas le problème, vous devez rouvrir le ticket en précisant ce qui ne convient pas.
- Si vous validez la solution proposée, vous devez fermer la demande.

Quand vous avez validé la réponse proposée, le ticket ne doit pas être utilisé pour poser de nouvelles questions et soumettre de nouvelles anomalies, ni rouvrir la demande. Il reste fermé et les nouvelles demandes doivent faire l'objet d'un nouveau ticket afin que le ticket ne traite que d'un sujet unique.

Vous pourrez toutefois demander un court complément de réponse en commentaire, et ce sans rouvrir le ticket.

**Pages connexes**

- [Comment remplir un ticket Jira](https://docs.hyland.com/access?ft:originId=nuxeo_studio_comment-remplir-un-ticket-jira_index)
- [Suivi des tickets client](https://docs.hyland.com/access?ft:originId=nuxeo_studio_suivi-des-tickets-client_index)
- [Gérer vos tickets de support](https://docs.hyland.com/access?ft:originId=nuxeo_studio_gerer-vos-tickets-de-support_index)
