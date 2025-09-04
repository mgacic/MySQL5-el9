Instaliraj ansible
Namjesti IP adrese u inventory.yml fileu kao u primjeru (IP adresa je adresa
servera na koji zelis instalirati MySQL)
ansible-playbook installMySQL5.yml -i inventory.yml --ask-pass
Lozinka kuje je trazi je root lozinka sa servera

Ako nemas root korisnika
lozinka je od korisnika sa sudo ovlastima
u inventory.yml stavi tog korisnika umjesto root-a
