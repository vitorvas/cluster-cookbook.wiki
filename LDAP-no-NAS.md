### Configuração LDAP no NAS

Endereço: `bau.usuarios.cdtn.br`

IP: `10.20.132.80`

***

## Instalação do LDAP server

O Synology NAS 1817+ disponibiliza pacotes variados para diferentes serviços.
Foi instalado o LDAP server via o instalador do NAS que é por interface gráfica 
e não exige documentação específica.

## Configuração do LDAP server

Arquivo de referência: [DirectoryServer_enu.pdf](https://github.com/vitorvas/cluster-cookbook/files/14876432/DirectoryServer_enu.pdf)

1. Criação de usuários no grupo padrão
2. Configuração dos clientes (nas máquinas Linux clientes)

### Usando o LDAP server via terminal

1. Painel de Controle -> Terminal e SNMP

User: `cfx`
Password: <apelido>

Os arquivos de configuração do LDAP Synology fica em

`/usr/syno/etc/openldap`


