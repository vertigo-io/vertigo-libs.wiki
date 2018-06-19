Liste des points "mystérieux" d'Orchestra qu'il me faut comprendre et plus tard documenter pour une utilisation en toute sécurité de l'outil.

**Pourquoi j'obtiens l'erreur suivante au second démarrage de mon application alors qu'au premier tout semblait bien se passer :**
`ERROR: insert or update on table "o_process_planification" violates foreign key constraint "fk_prp_pro_o_process"
  Détail : Key (pro_id)=(0) is not present in table "o_process".`

**Signification des paramètres du scheduler et de l'executor de process en mode supervisé (database) ? (avec en commentaire la signification supposée)** 

```xml
<plugin class="io.vertigo.orchestra.plugins.services.schedule.db.DbProcessSchedulerPlugin">
   <!-- Nom du noeud, supposément unique pour chaque instance? A prévoir dans la toolchain de déploiement?-->
   <param name="nodeName" value="node1" />
   <!-- Interval de passage du scheduler -->
   <param name="planningPeriodSeconds" value="2" />
   <!-- Entrée dans la base de processus en avance de xxx secondes -->
   <param name="forecastDurationSeconds" value="1200" />
</plugin>
<plugin class="io.vertigo.orchestra.plugins.services.execution.db.DbProcessExecutorPlugin">
   <!-- Pourquoi un node name potentiellement différent? -->
   <param name="nodeName" value="node1" />
   <!-- L'interval à laquelle le process d’exécution va passer -->
   <param name="executionPeriodSeconds" value="30" />
   <!-- Combien de processus peuvent être exécutés en même temps? -->
   <param name="workersCount" value="1" />
</plugin>
```

**Signification des états du scheduler? (avec significations supposées)**
* Waiting : Programmé, en attente d'exécution
* Reserved : ? Réservé par un noeud?
* Triggered : A été passé à la couche d'exécution
* Misfired : N'a pas pu être exécuté à cause de la période d'exécution ? (exemple : 3 jobs programmés, toutes les 10 secondes. Et une exécution toutes les 30 secondes. Les 2 premiers sont Misfired et le dernier est triggered).
* Canceled : Annulé avant exécution ?
* Rescued : ? Sauvé comment, par qui, au prix de son âme ?

A noter que dans le code java, seuls 4 état de planification sont référencés: 
Waiting, Triggered, Misfired, Rescued. L'état Reserved est utilisé dans une tâche KSP. Canceled lui ne semble pas référencé.

**Signification des états de l'exécuteur (significations supposées)**
* Waiting : passé en triggered par le scheduler, doit être exécuté?
* Reserved : ???
* Submitted : ???
* Done : Réalisé avec succès
* Running : En cours de réalisation. Semble plus corrélé avec le temps de passage de l'exécuteur que l'exécution réelle.
* Error : Tombé en erreur
* Canceled : Annulé par quelqu'un
* Aborted : Euh, pareil?
* Pending : ???

A noter que dans le code java, on n'a que 7 état d'exécution : Waiting, Submitted, Running, Done, Error, Aborted, Pending.
Manque : Reserved (utilisé dans ksp) et Canceled

**Pourquoi si j'en crois la supervision en BDD mon process met entre 20 à 30 secondes à s'exécuter ? (l'exécution est instantanée). Pourquoi la fin d'exécution n'est pas la fin d'exécution réelle?**

* table : o_process_execution
* planningPeriodSeconds (processScheduler) : 2
* forecastDurationSeconds (processScheduler) : 1200
* executionPeriodSeconds (processExecutor) : 30 

| pre_id | begin_time | end_time | pro_id | est_cd |
| --- | --- | --- | --- | --- |
| 1000 | 2018-06-19 14:01:01 | 2018-06-19 14:01:20 | 1000 | DONE
| 1020 | 2018-06-19 14:01:21 | 2018-06-19 14:01:50 | 1000 | DONE
| 1001 | 2018-06-19 14:02:00 | 2018-06-19 14:02:20 | 1000 | DONE
| 1021 | 2018-06-19 14:02:30 | 2018-06-19 14:02:50 | 1000 | DONE
| 1002 | 2018-06-19 14:02:51 | NULL | 1000 | RUNNING

**Dans la table o_activity_workspace, qu'est-ce que veut dire le booléen "is in/ is out"? Sur un même process, une exécution celui-ci est in, et le reste out**

**Qu'est-il préconisé pour l'entretien de la BDD? Orchestra est-il adapté à des exécutions très nombreuses et rapprochées dans le temps? Ex : Toutes les secondes pendant 2 minutes = 120 lignes en base**

