# Help Orçamentos — v4.0 beta

PWA para profissionais de manutenção predial e residencial. HTML, CSS e JavaScript, sem backend nesta versão.

## Executar
Sirva a pasta por HTTP local (por exemplo `python -m http.server 8000`) ou HTTPS. Abra index.html. O service worker requer localhost ou HTTPS. A primeira instalação requer internet para carregar jsPDF.

## Dados
As chaves localStorage anteriores foram preservadas. O painel soma todos os orçamentos salvos, não faturamento recebido. Exporte backups JSON regularmente e guarde-os em local seguro: contêm dados pessoais. A restauração substitui os dados locais após confirmação. Não há sincronização em nuvem.

## Validação antes de publicar
- Criar, editar, salvar e excluir orçamento; conferir painel.
- Exportar backup, restaurar em perfil de teste e comparar dados; rejeitar JSON inválido.
- Instalar online, desligar rede e gerar PDF e recibo.
- Inserir texto com caracteres HTML em cliente e serviço e conferir exibição literal.
- Conferir seis montantes de 2,40 m: seis barras de 3 m na estimativa conservadora.
- Conferir visual em celular e desktop.

## Limitações
Estimativas de materiais não substituem projeto ou plano de corte; montantes acima de 3 m exigem validação técnica. Guias e canaletas ainda usam metragem agregada. Não há autenticação, cobrança ou testes de navegador executados nesta entrega. Não publicar a beta antes de validar.
