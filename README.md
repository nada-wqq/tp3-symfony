•	Créer un formulaire de produit avec Symfony
	•	Importer Bootstrap 5 dans base.html.twig pour améliorer le style
	•	Créer le contrôleur avec make:controller ProductController
	•	Générer le formulaire avec make:form ProductOrderType
	•	Ajouter les champs : quantité (min/max), couleur (liste de choix) et bouton d’envoi
	•	Appliquer les classes Bootstrap aux champs du formulaire
	•	Utiliser handleRequest() dans le contrôleur pour traiter le formulaire
	•	Vérifier si le formulaire est soumis et valide
	•	Remplacer le formulaire HTML par form_start, form_widget et form_end dans Twig