## Ansible-lab dhcp dns nginx ad
# Description
Ce projet automatise la configuration d'un server dhcp, dns, ngnix et d'un 
servers windows qui joue le rôle de contrôleur de domaine  pour gerer les 
utilisateurs les ordinateurs et les objets
- vm_admin : server d'automatisation (ansible)
- vm_dhcp : dhcp server
- vm_dns : dns server
- vm_nginx : web server
- vm_ad : windows server
- vm_router : router (forwarders)
# Architecture
                    vm_dns     
        ssh      192.168.20.11     forwarders
vm_admin ----->     vm_dhcp       -----------> vm_router
                 192.168.20.10
                    vm_ad
                 192.168.20.13

                        
