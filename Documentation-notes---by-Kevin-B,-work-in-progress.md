Liste des points "mystérieux" d'Orchestra qu'il me faut comprendre et plus tard documenter pour une utilisation en toute sécurité de l'outil.

**Pourquoi j'obtiens l'erreur suivante au second démarrage de mon application alors qu'au premier tout semblait bien se passer :**
`ERROR: insert or update on table "o_process_planification" violates foreign key constraint "fk_prp_pro_o_process"
  Détail : Key (pro_id)=(0) is not present in table "o_process".`

**Signification des états du scheduler? (avec significations supposées)**
* Waiting : Programmé, en attente d'exécution
* Reserved : ? Réservé par un noeud?
* Triggered : 
* Misfired
* Canceled
* Rescued

A noter que dans le code java, seuls 4 état de planification sont référencés: 
Waiting, Triggered, Misfired, Rescued. L'état Reserved est utilisé dans une tâche KSP. Canceled lui ne semble pas référencé.

**Signification des états de l'exécuteur (significations supposées)**
* Waiting
* Reserved
* Submitted
* Done
* Running
* Error
* Canceled
* Aborted
* Pending

A noter que dans le code java, on n'a que 7 état d'exécution : Waiting, Submitted, Running, Done, Error, Aborted, Pending.
Manque : Reserved (utilisé dans ksp) et Canceled

**Pourquoi si j'en crois la supervision en BDD mon process met entre 20 à 30 secondes à s'exécuter (l'exécution est instantanée)**

1000	2018-06-19 14:01:01	2018-06-19 14:01:20					1000	DONE
1020	2018-06-19 14:01:21	2018-06-19 14:01:50					1000	DONE
1001	2018-06-19 14:02:00	2018-06-19 14:02:20					1000	DONE
1021	2018-06-19 14:02:30	2018-06-19 14:02:50					1000	DONE
1002	2018-06-19 14:02:51	2018-06-19 14:03:20					1000	DONE
1022	2018-06-19 14:03:21	2018-06-19 14:03:51					1000	DONE
1003	2018-06-19 14:04:00	2018-06-19 14:04:21					1000	DONE
1004	2018-06-19 14:04:30	2018-06-19 14:04:51					1000	DONE
1023	2018-06-19 14:04:51	2018-06-19 14:05:21					1000	DONE
1005	2018-06-19 14:05:21						1000	RUNNING
