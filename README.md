
# BBytes Enterprise IT Lab · Aula 02

**MAN-01.02** · Projeto 01 · Help Desk empresarial  
Miguel Nanga Manuel · 22 de dezembro de 2026 · Versão 1.0

## Conteúdos

1. [Servidor LAMP para o GLPI](#sec-01)
2. [Rede e servidor Apache](#sec-02)
3. [O site bbytes.test](#sec-03)
4. [Diagnóstico pelos registos](#sec-04)
5. [Recuperação do MariaDB](#sec-05)
6. [PHP-FPM e Apache](#sec-06)
7. [Teste de PHP no navegador](#sec-07)
8. [A base de dados glpi](#sec-08)
9. [Ligação do PHP ao MariaDB](#sec-09)
10. [Relógio e bloqueios da VM](#sec-10)
11. [Fecho da aula e avaliação](#sec-11)

---

<a id="sec-01"></a>

## 01 · Servidor LAMP para o GLPI

**Projeto 01 / Help Desk empresarial**

Montei um servidor web em Ubuntu, acedi ao site a partir do Windows e confirmei que o PHP consegue consultar a base de dados reservada ao GLPI.

### O que ficou demonstrado

| Teste efetuado | Resultado observado |
| --- | --- |
| Ubuntu e Windows 10 | O cliente abriu `bbytes.test` na rede privada. |
| Apache e PHP-FPM | O servidor respondeu com `200 OK`. A página indicou `fpm-fcgi` e mostrou a hora UTC. |
| Conta de aplicação | O MariaDB reconheceu `glpi_user@localhost` e selecionou a base `glpi`. |
| PHP no terminal e MariaDB | A consulta `SELECT DATABASE()` devolveu `glpi` na última tentativa. |

### Como usar este manual

Para rever o resultado, começa pelas secções [9](#sec-09) e [11](#sec-11). Para reproduzir a aula numa máquina nova, segue a partir da [secção 2](#sec-02). Cada bloco indica o que faz e o que observar. Evita repetir a criação de contas ou ficheiros na máquina já configurada.

> **Limites da validação**
>
> A instalação do GLPI fica para a aula seguinte. A consulta à base foi feita no terminal. Falta validar um pedido web que consulte a base através do PHP-FPM.

Registo de laboratório de Miguel Nanga Manuel. Os resultados foram registados a partir das capturas de 22 de dezembro de 2026. A versão para partilha omite credenciais e imagens do terminal.

---

<a id="sec-02"></a>

## 02 · Rede e servidor Apache

**Preparação / Ubuntu Server**

O pedido parte do cliente Windows e chega ao endereço privado do Ubuntu. O segundo adaptador dá ao servidor acesso aos repositórios para instalar os pacotes.

| Componente | Configuração do laboratório |
| --- | --- |
| Servidor | `bbytes-glpi-srv01` · Ubuntu Server 26.04.1 LTS |
| Adaptador 1 · Host-only | `enp0s3` com IP fixo `192.168.56.10/24` |
| Adaptador 2 · NAT | `enp0s8` com IP observado `10.0.3.15` |
| Cliente Windows 10 | `192.168.56.103` no registo do Apache |

### Confirmar a rede e instalar o serviço

```bash
ip -br a
ip route
sudo apt update
sudo apt install apache2
```

`ip -br a` resume as interfaces e os endereços. `ip route` mostra as rotas. A saída por omissão deve usar o NAT. `sudo` pede privilégios de administração. `apt update` atualiza a lista de pacotes e `apt install` instala o Apache.

### Verificar o serviço e a resposta HTTP

```bash
systemctl is-active apache2
sudo ss -ltnp
curl -I http://192.168.56.10/
```

`is-active` consulta o estado do serviço. `ss` mostra as portas TCP em escuta, os números e os processos. `curl -I` pede só os cabeçalhos. Nesta VM, o Apache 2.4.66 escutava na porta 80 e devolveu `HTTP/1.1 200 OK`.

### Corrigir o aviso AH00558, se surgir

```bash
sudo nano /etc/apache2/conf-available/servername.conf
sudo a2enconf servername
sudo apache2ctl configtest
sudo systemctl reload apache2
```

No editor, define `ServerName 192.168.56.10`. Guarda com Ctrl+O e Enter, depois sai com Ctrl+X. `a2enconf` ativa o ficheiro. `configtest` valida a sintaxe. Só usa `reload` para aplicar a configuração depois de obter `Syntax OK`.

> **Resultado**
>
> O aviso desapareceu. O IP abre o site predefinido do Apache. O nome bbytes.test identifica o site do laboratório.

### Documentação de referência

- [Ubuntu · Gestão de pacotes](https://documentation.ubuntu.com/server/how-to/software/package-management/)
- [Ubuntu · apache2ctl](https://manpages.ubuntu.com/manpages/resolute/man8/apachectl.8.html)

---

<a id="sec-03"></a>

## 03 · O site bbytes.test

**Apache / VirtualHost**

Dois sites podem partilhar o mesmo IP e a mesma porta. O Apache usa o nome enviado pelo cliente no cabeçalho Host para escolher o site.

### Separar os ficheiros do laboratório

```bash
sudo mkdir -p /var/www/bbytes/public
sudo nano /var/www/bbytes/public/index.html
sudo nano /etc/apache2/sites-available/bbytes.conf
```

`mkdir -p` cria os diretórios em falta. O primeiro `nano` abre a página inicial. Numa instalação nova, basta escrever `<h1>BBytes Enterprise IT Lab</h1>` para o teste. O segundo abre a configuração do site. Preserva a página original se já existir.

### Configuração de bbytes.conf

```apache
<VirtualHost *:80>
    ServerName bbytes.test
    DocumentRoot /var/www/bbytes/public
    <Directory /var/www/bbytes/public>
        Options -Indexes
        AllowOverride None
        Require all granted
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/bbytes-error.log
    CustomLog ${APACHE_LOG_DIR}/bbytes-access.log combined
</VirtualHost>
```

`DocumentRoot` aponta para a pasta publicada. `-Indexes` desativa a listagem de ficheiros. `AllowOverride None` ignora ficheiros `.htaccess`. `Require all granted` autoriza o acesso HTTP à pasta. Os dois últimos caminhos separam erros e acessos.

### Ativar e testar o site pelo nome

```bash
sudo a2ensite bbytes.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
sudo apache2ctl -S
curl -i -H 'Host: bbytes.test' http://192.168.56.10/
```

`a2ensite` ativa o site. Valida a sintaxe antes de recarregar. A opção `-S` mostra os sites configurados. `curl -i` mostra cabeçalhos e conteúdo. `-H` indica o nome do site mesmo quando se usa o IP.

> **No Windows 10 virtual**
>
> Para reproduzir o teste sem DNS, abre como administrador o ficheiro C:\Windows\System32\drivers\etc\hosts e acrescenta a linha 192.168.56.10 bbytes.test se faltar. Abre http://bbytes.test/ e confirma o título BBytes.

### Documentação de referência

- [Apache · Escolha do VirtualHost](https://httpd.apache.org/docs/2.4/vhosts/details.html)
- [Apache · Registos de acesso](https://httpd.apache.org/docs/2.4/logs.html)

---

<a id="sec-04"></a>

## 04 · Diagnóstico pelos registos

**INC-002 / Apache**

A página já abria, mas a consulta ao registo de acessos falhou. Comparei o nome definido no VirtualHost com o caminho que estava a tentar ler.

### Encontrar o ficheiro certo

```bash
sudo cat /etc/apache2/sites-enabled/bbytes.conf
sudo ls -lh /var/log/apache2/
sudo tail -n 10 /var/log/apache2/bbytes-access.log
```

`cat` mostra o ficheiro ativo. `ls -lh` permite conferir os nomes e tamanhos dos registos. `tail -n 10` lê as dez últimas linhas. É preciso um espaço entre `10` e o caminho do ficheiro.

> **INC-002 / Resolvido**
>
> A diretiva CustomLog tinha o nome bbytes-acess.log. Corrigi-o para bbytes-access.log no ficheiro do site, validei a sintaxe e recarreguei o Apache. Um novo pedido gerou uma linha no caminho esperado.

### Ler um pedido do cliente Windows

```text
192.168.56.103 - - [22/Dec/2026:17:43:30 +0000]
"GET / HTTP/1.1" 200 838 ... Edg/92.0.902.67
```

Excerto abreviado de uma única entrada, repartido em duas linhas para leitura.

| Campo | Como o interpretei |
| --- | --- |
| `192.168.56.103` | O pedido chegou do cliente Windows. O IP `192.168.56.10` aparece nos testes feitos no servidor. |
| `GET /` e `200` | O cliente pediu a página inicial e o Apache entregou-a com sucesso. |
| `Edg/92.0.902.67` | O navegador identificou-se como Microsoft Edge. A cadeia também contém nomes de outros navegadores. |
| `GET /favicon.ico` e `404` | Noutro pedido, o navegador tentou obter um ícone inexistente. A página inicial continuou disponível. |

### Acompanhar uma atualização no navegador

```bash
sudo tail -f /var/log/apache2/bbytes-access.log
```

A opção `-f` acompanha novas linhas. Atualiza a página com F5, confirma a hora e o IP do cliente e termina a leitura com Ctrl+C. O Apache continua em execução.

### Documentação de referência

- [Apache · Registos de acesso](https://httpd.apache.org/docs/2.4/logs.html)
- [Apache · Escolha do VirtualHost](https://httpd.apache.org/docs/2.4/vhosts/details.html)

---

<a id="sec-05"></a>

## 05 · Recuperação do MariaDB

**INC-003 / Serviço recuperado**

A instalação terminou com o serviço ativado para o arranque, mas em estado failed. Faltava o diretório /run/mysqld e o servidor não conseguia criar o ficheiro wsrep-start-position.

### Instalar e identificar o erro

```bash
sudo apt install mariadb-server
systemctl status mariadb --no-pager
ls -ld / /run /etc /usr /var /run/mysqld
```

O primeiro comando instala o servidor. `status` apresenta o estado e os registos recentes sem paginador. `ls -ld` inspeciona cada diretório, incluindo o próprio `/`. Sem essa barra, a consulta mostraria o diretório atual.

O aviso `Detected unsafe path transition` apontava para uma transição de `/` para `/run`. A raiz pertencia a uma conta comum. Os outros diretórios de sistema verificados pertenciam a `root:root`.

> **Intervenção específica desta VM**
>
> A alteração abaixo só se aplica à anomalia confirmada. Numa máquina saudável, ignora esta reparação. Nunca uses a opção recursiva -R na raiz. A origem da alteração de proprietário ficou por esclarecer.

### Repor a propriedade e o diretório de execução

```bash
sudo chown root:root /
sudo systemd-tmpfiles --create --prefix=/run/mysqld
ls -ld / /run/mysqld
```

`chown` repõe o proprietário e o grupo apenas em `/`. `systemd-tmpfiles` aplica as regras de criação com o prefixo indicado. A última linha confirmou `root:root` na raiz e `mysql:mysql` em `/run/mysqld`, ambos com modo 755.

### Arrancar e validar com uma consulta

```bash
sudo systemctl start mariadb
systemctl is-active mariadb
sudo mariadb -e "SELECT VERSION();"
```

`start` inicia o serviço e `is-active` consulta o estado atual. `mariadb -e` executa o SQL e sai. `SELECT VERSION()` confirmou que o servidor responde a consultas.

> **Resultado observado**
>
> Serviço ativo. O MariaDB 11.8.6 aceitou ligações locais e o registo de arranque indicou 127.0.0.1 na porta 3306. A persistência após um novo arranque ainda não foi testada.

### Documentação de referência

- [MariaDB · Serviço systemd](https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd)
- [MariaDB · Criação de /run/mysqld](https://jira.mariadb.org/browse/MDEV-15502)
- [Ubuntu · systemd-tmpfiles](https://manpages.ubuntu.com/manpages/resolute/man8/systemd-tmpfiles.8.html)

---

<a id="sec-06"></a>

## 06 · PHP-FPM e Apache

**Integração / PHP 8.5.4**

O PHP da linha de comandos e o PHP-FPM são duas formas de executar PHP. O primeiro permite testar código no terminal. O segundo trata os pedidos que o Apache lhe encaminha.

### Instalar os componentes e validar a versão

```bash
sudo apt install php-cli php-fpm php-mysql
php -v
systemctl is-active php8.5-fpm
```

`php-cli` fornece o interpretador do terminal. `php-fpm` instala o gestor de processos PHP e `php-mysql` inclui o conector MySQLi usado com MariaDB. `php -v` mostrou 8.5.4 e o serviço devolveu `active`. Adapta o número do serviço se a versão diferir.

### Ativar a integração com o Apache

```bash
sudo a2enmod proxy_fcgi setenvif
sudo a2enconf php8.5-fpm
sudo apache2ctl configtest
sudo systemctl reload apache2
```

`a2enmod` ativa o encaminhamento FastCGI e o tratamento de variáveis do pedido. `a2enconf` ativa a configuração do PHP-FPM. Confirma `Syntax OK` antes de recarregar o Apache.

### Instalar e conferir as extensões

```bash
sudo apt install php-curl php-gd php-intl php-mbstring \
  php-xml php-zip php-bcmath php-bz2
sudo systemctl restart php8.5-fpm
php-fpm8.5 -m | head -n 20
php-fpm8.5 -m
```

A barra invertida continua o comando na linha seguinte. `restart` reinicia o PHP-FPM para carregar as extensões. `-m` lista os módulos e `head -n 20` mostra os primeiros vinte quando a lista excede o ecrã.

| Módulos observados | Utilização no laboratório |
| --- | --- |
| `mysqli`, `pdo_mysql` | Comunicar com o MariaDB. O teste utilizou MySQLi. |
| `curl`, `gd`, `intl`, `mbstring` | Tratar pedidos, imagens, idiomas e texto. |
| `dom`, `SimpleXML`, `bcmath` | Processar XML e cálculos de precisão. |
| `openssl`, `zip`, `bz2` | Suportar ligações cifradas e arquivos comprimidos. |

Usei a lista de pré-requisitos do GLPI 11 como referência. A versão final da aplicação deverá ser validada com o respetivo instalador.

### Documentação de referência

- [Apache · FastCGI](https://httpd.apache.org/docs/2.4/en/mod/mod_proxy_fcgi.html)
- [GLPI · Pré-requisitos](https://glpi-install.readthedocs.io/pt/latest/prerequisites.html)
- [Ubuntu · PHP-FPM](https://manpages.ubuntu.com/manpages/resolute/man8/php-fpm8.5.8.html)

---

<a id="sec-07"></a>

## 07 · Teste de PHP no navegador

**Validação / HTTP e FastCGI**

Uma página de diagnóstico temporária permitiu verificar a versão, a interface de execução e a hora calculada no servidor. O teste pode ser repetido a partir das duas máquinas.

### Criar a página de diagnóstico

```bash
sudo nano /var/www/bbytes/public/teste.php
```

O editor abre um ficheiro dentro da pasta publicada pelo site. Numa instalação nova, guarda o exemplo mínimo abaixo. Não substituas um ficheiro existente sem rever o conteúdo.

```php
<!doctype html>
<html lang="pt-PT">
<meta charset="utf-8">
<title>BBytes | Diagnóstico PHP</title>
<h1>PHP operacional</h1>
<p>Versão <?= PHP_VERSION ?></p>
<p>Interface <?= PHP_SAPI ?></p>
<p>Hora UTC <?= gmdate('H:i:s') ?></p>
</html>
```

A forma abreviada `<?= ... ?>` escreve o valor na página. `PHP_VERSION` indica a versão. `PHP_SAPI` identifica a interface que executou o código. `gmdate` calcula a hora UTC no servidor.

### Consultar o site pelo Ubuntu e pelo Windows

```bash
curl -i -H 'Host: bbytes.test' http://192.168.56.10/teste.php
```

O cabeçalho `Host` seleciona o site do laboratório. Verifica os cabeçalhos e procura no corpo da resposta os valores calculados pelo PHP. No Windows 10, abre `http://bbytes.test/teste.php` no navegador.

| Origem do pedido | Resultado observado |
| --- | --- |
| Ubuntu · curl | `HTTP/1.1 200 OK`, PHP 8.5.4, interface `fpm-fcgi` e hora 22:30:28 UTC. |
| Windows 10 · Edge | A página apresentou a mesma versão e interface, com a hora 22:31:20 UTC. |

> **O que confirma a execução**
>
> O código gerou valores diferentes para a hora em cada pedido. A interface fpm-fcgi identifica o PHP-FPM. Esta página não acede à base de dados.

O laboratório usou HTTP na rede privada. A página divulga dados técnicos do servidor. Retira-a depois dos testes e verifica o resultado na [secção 11](#sec-11).

### Documentação de referência

- [PHP · Interface de execução](https://www.php.net/manual/pt_BR/function.php-sapi-name.php)
- [Apache · FastCGI](https://httpd.apache.org/docs/2.4/en/mod/mod_proxy_fcgi.html)

---

<a id="sec-08"></a>

## 08 · A base de dados glpi

**MariaDB / Conta de aplicação**

O GLPI terá uma conta local própria. Esta separação permite conceder permissões na base da aplicação sem usar a conta administrativa no instalador.

### Identificar as contas e bases existentes

```bash
sudo mariadb -e "SELECT User, Host FROM mysql.global_priv;"
sudo mariadb -e "SHOW DATABASES;"
```

A primeira consulta listou `mariadb.sys`, `mysql` e `root` em `localhost`. A segunda mostrou as quatro bases de sistema. Preserva estas contas e bases. A eliminação de utilizadores do Ubuntu também pode afetar serviços e o acesso administrativo.

### Criar os objetos uma única vez

```bash
sudo env MYSQL_HISTFILE=/dev/null mariadb
```

Abre o cliente administrativo sem guardar o histórico SQL desta sessão. O que escreveres continua visível no ecrã. O bloco seguinte é um modelo para uma instalação nova. Substitui o marcador por uma palavra-passe exclusiva e não partilhes a sessão.

```sql
CREATE DATABASE glpi CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
SHOW CREATE DATABASE glpi;
CREATE USER 'glpi_user'@'localhost'
  IDENTIFIED BY '<SUBSTITUIR_LOCALMENTE>';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi_user'@'localhost';
exit
```

`utf8mb4` define a codificação e `COLLATE` as regras de comparação de texto. `SHOW CREATE DATABASE` confirma ambas. `CREATE USER` cria a conta local. `GRANT` atribui privilégios sobre `glpi.*`. `exit` regressa ao terminal.

> **Erro 1133 resolvido**
>
> Faltava a letra final em glpi_use. A conta existente chamava-se glpi_user. O comando GRANT com o nome correto foi aceite. As permissões atribuídas limitam-se à base glpi.

### Testar o acesso da aplicação

```bash
mariadb -u glpi_user -p -D glpi -e "SELECT CURRENT_USER(), DATABASE();"
```

`-u` escolhe o utilizador, `-p` pede a palavra-passe em separado e `-D` seleciona a base. A consulta devolveu `glpi_user@localhost` e `glpi`. O próprio utilizador conseguiu entrar sem recorrer a `sudo`.

> **Antes de reutilizar o ambiente**
>
> Uma credencial de teste ficou visível numa captura. A mudança não foi confirmada. Substitui-a antes de partilhar a máquina ou usar o ambiente fora deste laboratório.

### Documentação de referência

- [MariaDB · Permissões](https://mariadb.com/docs/server/reference/sql-statements/account-management-sql-statements/grant)
- [MariaDB · Cliente e histórico](https://mariadb.com/docs/server/clients-and-utilities/mariadb-client/mariadb-command-line-client)
- [MariaDB · Criar a base de dados](https://mariadb.com/docs/server/reference/sql-statements/data-definition/create/create-database)

---

<a id="sec-09"></a>

## 09 · Ligação do PHP ao MariaDB

**Etapa 14 / Teste final no terminal**

O último teste usa o conector MySQLi do PHP para iniciar uma sessão como glpi_user e perguntar ao MariaDB qual é a base de dados selecionada.

### Reproduzir o teste no terminal do Ubuntu

Se estiveres em `MariaDB [glpi]>`, escreve `exit`. No terminal do Ubuntu, executa o bloco completo. Se faltar a palavra-passe, `fwrite` avisa e `exit(1)` termina o teste.

```bash
php -r '
$p = shell_exec("systemd-ask-password -n --timeout=0 GLPI");
if (!is_string($p) || $p === "") {
    fwrite(STDERR, "Sem entrada.\n");
    exit(1);
}
$db = new mysqli("localhost", "glpi_user", $p, "glpi");
echo $db->query("SELECT DATABASE()")->fetch_column(), PHP_EOL;
'
```

`php -r` executa diretamente o código entre as aspas simples. Se surgir `>`, a linha ainda está incompleta. Fecha a aspa na última linha. Introduz a palavra-passe só quando aparecer o pedido `GLPI` e confirma com Enter.

`shell_exec` recolhe a entrada de `systemd-ask-password`. A opção `-n` retira a quebra de linha final e `--timeout=0` permite esperar pela introdução. Não executes o pedido de palavra-passe isoladamente, pois a saída iria para o terminal.

`new mysqli` abre a ligação local. `query` executa a consulta e `fetch_column` lê a primeira coluna. `echo` escreve o resultado e `PHP_EOL` termina a linha.

> **Resultado observado / glpi**
>
> A última execução devolveu `glpi` e regressou ao terminal. O PHP da linha de comandos autenticou-se e consultou a base selecionada. Não é preciso recriar a conta nem a base.

### Como interpretar as tentativas anteriores

| Mensagem | Interpretação e ação |
| --- | --- |
| `Timer expired` | O pedido expirou. Repete o teste com o bloco acima. |
| `using password: NO` | O cliente não enviou uma palavra-passe. Confirma que escreveste no pedido GLPI. |
| `using password: YES` | Foi enviada uma palavra-passe e o acesso falhou. Confirma a conta, o teclado e o acesso no cliente MariaDB. |
| `Can't turn off logging` | O utilitário de alteração pediu um privilégio adicional. Mantém a conta da aplicação sem o privilégio global SUPER. |

### Documentação de referência

- [PHP · Ligações MySQLi](https://www.php.net/manual/en/mysqli.quickstart.connections.php)
- [Ubuntu · Pedido de palavra-passe](https://manpages.ubuntu.com/manpages/noble/man1/systemd-ask-password.1.html)

---

<a id="sec-10"></a>

## 10 · Relógio e bloqueios da VM

**INC-001 / Em observação**

O Ubuntu registou bloqueios de CPU e atrasos do relógio. A sincronização foi reposta durante a sessão. A causa dos bloqueios ainda precisa de confirmação.

### Ler os avisos do arranque atual

```bash
systemctl --failed --no-pager
sudo journalctl -b --utc --no-pager \
  -g 'soft lockup|stall on CPU|watchdog timeout|system clock'
```

`--failed` lista serviços e outras unidades em falha nesse momento. `journalctl` lê o histórico. `-b` seleciona o arranque atual, `--utc` uniformiza o fuso e `-g` filtra as mensagens. Zero falhas atuais pode coexistir com alertas anteriores.

Os avisos `soft lockup` indicaram períodos de 27 a 196 segundos. Vários serviços excederam o tempo de resposta do watchdog, incluindo os de rede, início de sessão e registos.

### Comparar a hora com as fontes de rede

```bash
chronyc tracking
chronyc sources -v
```

`tracking` compara o relógio do sistema com a referência de tempo. `sources -v` lista os servidores disponíveis e explica os símbolos. A marca `^*` assinalou a fonte escolhida.

> **Intervenção pontual**
>
> O desvio observado era de cerca de 1 h 47 min 37 s. Um salto de hora pode afetar tarefas agendadas ou transações. Usa makestep apenas perante um desvio confirmado e num momento adequado.

```bash
sudo chronyc makestep
chronyc tracking
systemctl is-active apache2 mariadb
```

`makestep` aplicou a correção imediata e devolveu `200 OK`. A nova medição indicou cerca de 0,13 microssegundos de avanço e estado `Normal`. Apache e MariaDB estavam ativos.

### Comparar com o Windows anfitrião

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='System'
    ProviderName='Microsoft-Windows-Power-Troubleshooter'
    Id=1
} -MaxEvents 8 | Format-List Message
```

No PowerShell, este filtro mostra as mensagens das últimas reativações. As capturas revelaram cinco suspensões ao fim do dia. Os desvios de hora dificultam a comparação direta. Repete o teste com o anfitrião acordado e compara novos eventos em UTC.

### Documentação de referência

- [Chrony · Sincronização](https://chrony-project.org/doc/latest/chronyc.html)
- [Linux · Alertas de CPU](https://docs.kernel.org/admin-guide/lockup-watchdogs.html)
- [Microsoft · Eventos do Windows](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-5.1)

---

<a id="sec-11"></a>

## 11 · Fecho da aula e avaliação

**Aula 02 / Verificações finais**

A parte prática terminou com uma consulta bem-sucedida. As caixas abaixo assinalam verificações por concluir antes de guardar um novo ponto de restauro.

### Retirar o diagnóstico temporário

```bash
sudo rm -i /var/www/bbytes/public/teste.php
curl -I -H 'Host: bbytes.test' http://192.168.56.10/teste.php
curl -I -H 'Host: bbytes.test' http://192.168.56.10/
```

Usa a primeira linha apenas se `teste.php` ainda for o ficheiro temporário da aula. `rm -i` pede confirmação. Verifica o caminho antes de aceitar. Os dois pedidos seguintes mostram apenas os cabeçalhos das respostas.

- [ ] Confirmar `404` no endereço de teste e `200` na página principal, preservando `index.html`.

### Verificar o estado do servidor

```bash
systemctl is-active apache2 php8.5-fpm mariadb
systemctl --failed --no-pager
chronyc tracking
```

O primeiro comando deve mostrar `active` três vezes, pela ordem indicada. O segundo permite rever falhas atuais. O último permite confirmar se o relógio continua sincronizado.

- [ ] Rever os três serviços, a hora e os avisos de CPU no próximo arranque.
- [ ] Guardar uma cópia dos ficheiros importantes. Se quiseres criar um snapshot, encerra primeiro a VM pelo Ubuntu e usa a opção de instantâneos do VirtualBox. Sugestão de nome para o novo estado — `BBYTES-GLPI-SRV01-LAMP`.

### Avaliação rápida

1. Porque é que o IP e o nome bbytes.test podem abrir páginas diferentes no mesmo servidor?
2. Que informação na página teste.php identificou o PHP-FPM, além do código HTTP 200?
3. Como pode o MariaDB estar `enabled` e `failed` ao mesmo tempo? Que diretório faltava?
4. Que permissões recebeu glpi_user e a que base de dados se aplicam?
5. O que demonstra o resultado glpi no terminal? Que ligação falta testar através do navegador?

> **Próxima aula**
>
> Instalar o GLPI, verificar os requisitos da versão escolhida e validar o acesso da aplicação à base de dados através do PHP-FPM.

### Documentação de referência

- [Oracle · Máquinas virtuais](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)
