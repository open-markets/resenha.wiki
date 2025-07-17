## Etapa 1: OEF (Open Events Format)

> Nessa etapa vamos refinar a definição do `OEF v1` e criar os 2 apps, de edição e visualização de OEF.

### OEF v1
- **Pacote NPM**: Um pacote NPM chamado `@open-markets/oef` que possui definições de tipo e ferramentas de desenvolvimento para o formato OEF.
  - [x] Tipos
  - [x] Mocks
  - [ ] Parser/Dumper: _Funções TS para converter um arquivo `.oef` em um objeto JavaScript (e vice-versa)._
  - `OEFService`
    - [ ] Core: _Classe que pode ser instanciada fora da lib; gerencia os Calendários salvos através de um adapter; permite a sincronização de Calendários atuais e a inserção de novos através de URL._
    - [ ] NodeJS FS Adapter
    - [ ] BrowserDB Adapter
  - [ ] Publicar o Pacote

### Resenha App v1

- **Projeto**: Um projeto Vue3+Vuetify chamado `@open-markets/resenha-app` que permite a visualização de `OEF Calendars & Events`.
  - [x] Criar Projeto no Repositório
  - [x] Criar Layout Base de App Mobile
  - Engine
    - [ ] `CalendarStore`: Uma store pinia que armazena e gerencia as agendas disponíveis no dispositivo.
    - [ ] `DeviceStore`: Uma store pinia que armazena e gerencia configurações do dispositivo.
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
      - [ ] Adaptar Layout e Tema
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

## Etapa 2:

-

## Etapa 3:

-
