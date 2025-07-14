<html>
<body>
<h1>✅ Documentação do Script de Backup MySQL/MariaDB - MS Windows</h1>
<p>Este script é uma solução robusta para automação de backup, verificação de integridade e gerenciamento de backups de bancos de dados MySQL/MariaDB, com foco em segurança, logs e flexibilidade.</p>
<h2><strong>1. Funcionalidades principais</strong></h2>
<h3>✅ Backup</h3>
<ul>
<li>
<p>Realiza <strong>backup completo</strong> de todos os bancos de dados.</p>
</li>
<li>
<p>Realiza <strong>backup de banco específico</strong>.</p>
</li>
<li>
<p>Realiza <strong>backup de tabela específica</strong> (quando <code inline="">-t</code> é especificado com <code inline="">-d</code>).</p>
</li>
<li>
<p>Gera automaticamente <strong>checksum SHA256</strong> para cada dump.</p>
</li>
<li>
<p>Opcionalmente <strong>compacta</strong> o backup em <code inline="">.tar.zst</code>.</p>
</li>
</ul>
<h3>✅ Verificação de integridade</h3>
<ul>
<li>
<p>Verifica existência de arquivos <code inline="">.sql</code> e <code inline="">.sha256</code>.</p>
</li>
<li>
<p>Valida <strong>checksums SHA256</strong> dos arquivos.</p>
</li>
<li>
<p>Garante a presença da linha final típica <code inline="">Dump completed on ...</code>.</p>
</li>
<li>
<p>Verifica se todas as tabelas do banco estão presentes no dump.</p>
</li>
</ul>
<h3>✅ Exclusão de backups antigos</h3>
<ul>
<li>
<p>Exclui backups com mais de <strong>N dias</strong>, incluindo <code inline="">.sql</code> e <code inline="">.sha256</code>.</p>
</li>
<li>
<p>Remove o diretório inteiro se contiver <strong>apenas arquivos <code inline="">.sql</code> e <code inline="">.sha256</code></strong>.</p>
</li>
<li>
<p>Mantém o diretório se houver outros arquivos não relacionados.</p>
</li>
</ul>
<h3>✅ Coleta de informações do SGBD</h3>
<ul>
<li>
<p>Mostra a <strong>versão do MySQL/MariaDB</strong>.</p>
</li>
<li>
<p>Lista <strong>bancos de dados</strong> e seus <strong>tamanhos</strong>.</p>
</li>
<li>
<p>Lista <strong>usuários</strong> e <strong>hosts</strong>.</p>
</li>
<li>
<p>Lista <strong>privilégios concedidos</strong>.</p>
</li>
<li>
<p>Mostra o número de <strong>conexões ativas</strong>.</p>
</li>
</ul>
<hr>
<h2><strong>2. Pré-requisitos e segurança</strong></h2>
<ul>
<li>
<p>Checa dependências obrigatórias:</p>
<ul>
<li>
<p><code inline="">mysql.exe</code></p>
</li>
<li>
<p><code inline="">mysqldump.exe</code></p>
</li>
<li>
<p><code inline="">mysqladmin.exe</code></p>
</li>
<li>
<p><code inline="">tar.exe</code></p>
</li>
<li>
<p><code inline="">zstd.exe</code></p>
</li>
</ul>
<p>💡 Dica: Para funcionamento do algoritmo de compactação <strong>zstd (Zstandard)</strong> será necessário baixar e instalar a versão para Windows. Acesse o site <a href="https://github.com/facebook/zstd" target="_blank">Projeto Zstandard</a>.</p>
</li>
<li>
<p>Verifica a existência e permissões de escrita do diretório <strong>padrão de destino</strong>.</p>
</li>
<li>
<p>Verifica ou cria automaticamente a conta <code inline="">SGBDUsername</code> com as permissões adequadas:</p>
<ul>
<li>
<p><code inline="">SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER, ALTER ROUTINE, EXECUTE</code></p>
</li>
</ul>
</li>
<li>
<p>Utiliza <code inline="">.my.cnf.tmp</code> <strong>temporário</strong> para armazenar credenciais, evitando exposição em linha de comando.</p>
</li>
<li>
<p>Garante a remoção segura do <code inline="">.my.cnf.tmp</code> após o uso.</p>
</li>
</ul>
<hr>
<h2><strong>3. Modos de operação</strong></h2>
<h3>✅ Modo Interativo</h3>
<ul>
<li>
<p>Exibe <strong>menu amigável</strong> com todas as opções.</p>
</li>
<li>
<p>Usuário escolhe:</p>
<ul>
<li>
<p>Backup completo</p>
</li>
<li>
<p>Backup de banco</p>
</li>
<li>
<p>Backup de tabela</p>
</li>
<li>
<p>Exclusão de backups antigos</p>
</li>
<li>
<p>Verificação de integridade</p>
</li>
<li>
<p>Coleta de informações do SGBD</p>
</li>
<li>
<p>Verificação de pré-requisitos</p>
</li>
</ul>
</li>
</ul>
<h3>✅ Modo via Argumentos (Automático)</h3>

Opção | Descrição
-- | --
-a, --all | Backup de todos os bancos
-d, --database <nome> | Backup de banco específico
-t, --table <tabela> | Backup de tabela específica (requer -d)
-o, --output <diretório> | Define diretório de destino
-c, --compress | Compacta o backup em .tar.zst
-r, --remove <dias> | Remove backups com mais de N dias
-v, --verify | Verifica integridade de um backup
-k, --check | Checa pré-requisitos
-i, --info | Coleta informações do MySQL/MariaDB
-l, --log | Habilita log em arquivo
-h, --help | Exibe ajuda


<hr>
<h2><strong>4. Estrutura e fluxos principais</strong></h2>
<h3>✅ Estrutura</h3>
<ul>
<li>
<p>Variáveis principais configuráveis: <code inline="">MySQLBinPath</code>, <code inline="">SGBDHost</code>, <code inline="">SGBDPort</code>, <code inline="">SGBDUsername</code>, <code inline="">SGBDPassword</code>, <code inline="">DefaultBackupDir</code>.</p>
</li>
<li>
<p>Funções:</p>
<ul>
<li>
<p><code inline="">Backup-AllDatabases</code></p>
</li>
<li>
<p><code inline="">Backup-Database</code></p>
</li>
<li>
<p><code inline="">Backup-Table</code></p>
</li>
<li>
<p><code inline="">Delete-OldBackups</code></p>
</li>
<li>
<p><code inline="">Verify-BackupIntegrity</code></p>
</li>
<li>
<p><code inline="">Check-MySQLInfo</code></p>
</li>
<li>
<p><code inline="">Check-Prerequisites</code></p>
</li>
<li>
<p><code inline="">Create-MyCnf</code> e <code inline="">Remove-MyCnf</code> para segurança</p>
</li>
<li>
<p><code inline="">Rotate-LogFile</code> para rotação de logs</p>
</li>
</ul>
</li>
<li>
<p>Utiliza <code inline="">Write-LogInfo</code>, <code inline="">Write-LogSuccess</code>, <code inline="">Write-LogError</code>, <code inline="">Write-LogWarn</code> para logs coloridos.</p>
</li>
<li>
<p>Parsing de argumentos e menu interativo.</p>
</li>
</ul>
</body>
</html>