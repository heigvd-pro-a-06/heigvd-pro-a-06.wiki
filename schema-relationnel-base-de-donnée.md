# Forum de Discussion web : schema relationnel.
Date  : 16. Mars 2019

# Relations


Departement(<u>departement_id</u>, nom_departement)

Roles(<u>role_id</u>, nom_role)

Utilisateur(<u>utilisateur_id</u>, nom_utilisateur, mail_utilisateur, mot_de_passe, role_utilisateur)

*Utilisateur.roleUtilisateur reference Roles.roleID, not null.*

Appartient(<u>departement_id</u>, <u>utilisateur_id</u>)

*Appartient.departementID reference Departement.departementID, not null.*

*Appartient.utilisateurID reference Utilisateur.utilisateurID, not null.*

Discussion(<u>discussion_id</u>, sujet, msgracine_id, utilisateur_id)

*Discussion.utilisateurID reference Utilisateur.utilisateurID, not null.* 

*Discussion.msgRacineID reference Message.messageID, not null.*

Message(<u>message_id</u>, date_creation, contenu, score, utilisateur_id, discussion_id, super_message_id).

*Message.utilisateurID reference Utilisateur.utilisateurID, not null.*

*Message.discussionID reference Discussion.discussionID,not null.*

*Message.superMessageID reference Message.messageID, nullable.*

Message_family(<u>message_parent</u>,<u>message_fils</u>).

*Message_family.message_parent reference Message.message_id, not null.*

*Message_family.message_fils reference Message.message_id,not null.*

Vote(<u>message_id</u>, <u>utilisateur_id</u>, up_vote).

*Vote.IDmsg reference Messages.IDmsg, not null.*

*Vote.IDuser reference Users.IDuser, not null.*

Est_Lier(<u>discussion_id</u>, <u>tag_id</u>)

*Est_Lié.discussionID reference Discussion.discussionID, NOT NULL*

*Est_Lié.valeur reference Tag.tag_id*

Tag(<u>tag_id</u>, nom, prioritaire, rang).


