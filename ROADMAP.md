## Etapa 1: OEF (Open Events Format)

> Estabelecer a definição do `OEF v1` e criar os 2 apps, de edição e visualização de OEF.

### OEF v1
- `@open-markets/oef`: Um pacote NPM que possui definições de tipo e ferramentas de desenvolvimento para o formato OEF.
  - [x] Tipos
  - [x] Mocks
  - [ ] Parser/Dumper: _Funções TS para converter um arquivo `.oef` em um objeto JavaScript (e vice-versa)._
  - `OEFService`
    - [ ] Core: _Classe que pode ser instanciada fora da lib; gerencia os Calendários salvos através de um adapter; permite a sincronização de Calendários atuais e a inserção de novos através de URL._
    - [ ] NodeJS FS Adapter
    - [ ] BrowserDB Adapter
  - [ ] Publicar o Pacote

### Resenha Vue

- `@open-markets/resenha-vue`: Um pacote NPM que oferece utilitários Vue para lidar com Calendários e Eventos OEF.
  - Engine
    - [ ] `CalendarStore`: Uma store pinia que armazena e gerencia as agendas disponíveis no dispositivo.
    - [ ] `DeviceStore`: Uma store pinia que armazena e gerencia configurações do dispositivo.
  - Temas Vuetify
    - [ ] Padrão Claro
    - [ ] Padrão Escuro
    - [ ] +1
  - Páginas
    - Evento
      - [x] Layout Base
      - [ ] Suporte a `ImageMedia`
      - Suporte a `PostMedia`
        - [ ] TikTok
        - [ ] Instagram
        - [ ] Facebook
        - [ ] LinkedIn
      - Suporte a `VideoMedia`
        - [ ] YouTube
        - [ ] Vimeo
        - [ ] GoogleDrive
    - Mapa
      - [x] Layout Base
      - [x] Integração com Leaflet
      - [ ] Vincular com a _CalendarStore_
      - [ ] Incluir Títulos no Mapa
    - Calendário
      - [x] Layout Base
      - [x] Integração com Schedule-X
      - [ ] Vincular com a _CalendarStore_
      - [ ] Adaptar Schedule-X ao Layout e Tema
    - Feed
      - [ ] Layout Base
      - [ ] Vincular com a _CalendarStore_
      - ...

### Resenha App v1

- `@open-markets/resenha-app`: Um projeto Vue3+Vuetify que permite a visualização de `OEF Calendars & Events`.
  - [x] Criar Projeto no Repositório
  - [x] Criar Layout Base de App Mobile
  - Páginas
    - Configuração > Servidores
      - [ ] Layout Base
      - [ ] Vincular com a _CalendarStore_
      - [ ] Visualizar Informações do Servidor
      - [ ] Adicionar Servidor via URL
      - [ ] Remover Servidor
      - [ ] Adicionar Servidor via QRCode
    - Configuração > Dispositivo
      - [x] Layout Base
      - [ ] Vincular com a _DeviceStore_
      - [ ] Temas de UI: _Padrão Claro, Padrão Escuro, +1_
      - [ ] Sincronização: _Ao Abrir o App (S/N), Diária (S/N+Horário)_
      - [ ] Backup: _Botão de Backup Manual_
      - [ ] Backup Google Drive: _Switch que ativa um backup no Google Drive todo fim de dia_
  - [ ] Criar PWA/TWA
  - [ ] Publicar na F-Droid Store
  - [ ] Publicar na Play Store
  - [ ] Publicar na App Store

### Resenha Editor App v1

- `@open-markets/resenha-editor-app`: Um projeto Vue3+Vuetify que permite a edição de `OEF Calendars & Events`.
  - [x] Criar Projeto no Repositório
  - [x] Criar Layout Base de App Mobile
  - Páginas
    - Servidor
      - Local
        - [ ] Import de Calendário .oef
        - [ ] Export de Calendário .oef
        - [ ] Sincronizar
      - Google Drive
        - [ ] Integração com API do Google
        - [ ] Integração com Conta do Dispositivo (Mobile)
        - [ ] Sincronizar
      - FTP
        - [ ] Integração com FTP
        - [ ] Sincronizar
    - Informações
      - [ ] Layout Base
      - [ ] Vincular com a _CalendarStore_
      - ...
    - Formulário de Evento
      - [ ] Layout Base
      - ...
    - Configuração > Dispositivo
      - [x] Layout Base
      - [ ] Vincular com a _DeviceStore_
      - [ ] Temas de UI: _Padrão Claro, Padrão Escuro, +1_
  - [ ] Criar PWA/TWA
  - [ ] Publicar na F-Droid Store
  - [ ] Publicar na Play Store
  - [ ] Publicar na App Store

## Etapa 2: Tracker

> Criar uma central de Calendários que permite a busca em linguagem natural.

## Etapa 3: Algoritmo de Recomendação

> Criar um algoritmo de recomendação que pode rodar no Tracker ou no dispositivo do usuário.
