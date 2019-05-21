# Forum de Discussion web : schema relationnel.
Date  : 16. Mars 2019

# Relations

Departement(<u>departement_id</u>, nom_departement)

Role(<u>role_id</u>, nom_role)

Utilisateur(<u>utilisateur_id</u>, nom_utilisateur, mail_utilisateur, mot_de_passe, role_utilisateur)

*Utilisateur.role_utilisateur reference Role.role_id, not null.*

Appartient(<u>departement_id</u>, <u>utilisateur_id</u>)

*Appartient.departement_id reference Departement.departement_id, not null.*

*Appartient.utilisateur_id reference Utilisateur.utilisateur_id, not null.*

Discussion(<u>discussion_id</u>, sujet, msgracine_id, utilisateur_id)

*Discussion.utilisateur_id reference Utilisateur.utilisateur_id, not null.* 

*Discussion.msgracine_id reference Message.message_id, not null.*

Messages(<u>message_id</u>, date_creation, contenu, score, utilisateur_id, discussion_id, super_message_id)

*Messages.utilisateur_id reference Utilisateur.utilisateur_id, not null.*

*Messages.discussion_id reference Discussion.discussion_id,not null.*

*Messages.super_message_id reference Messages.message_id, nullable.*

Vote(<u>message_id,</u> <u>utilisateur_id</u>, up_vote).

*Vote.message_id reference Messages.message_id, not null.*

*Vote.utilisateur_id reference Users.utilisateur_id, not null.*

Est_Lier(<u>discussion_id</u>, <u>tag_id</u>)

*Est_Lier.discussion_id reference Discussion.discussion_id, NOT NULL*

*Est_Lier.tag_id reference Tag.tag_id*

Tag(<u>tag_id</u>, nom, prioritaire, rang).


Message_Family(<u>message_parent</u>, <u>message_fils</u>).

*Message_Family.message_id reference Messages.message_id, not null.*

*Message_Family.message_id reference Messages.message_id, not null.*