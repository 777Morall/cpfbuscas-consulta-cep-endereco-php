# Consulta CEP e endereço em PHP

Exemplos PHP para buscar por CEP ou endereço com UF, logradouro e cidade usando a API CPF Buscas.

> **Conheça o CPF Buscas:** use os módulos do painel ou integre seu sistema pela API. [Acesse cpfbuscas.com.br](https://cpfbuscas.com.br/?utm_source=github&utm_medium=readme&utm_campaign=modulos_php), [compare os planos](https://cpfbuscas.com.br/api) e [crie sua conta](https://cpfbuscas.com.br/cadastro). Painel e API têm contratações separadas.

## Exemplo disponível

Demonstra duas entradas para um cadastro: busca direta por CEP e busca de endereço por UF, logradouro e cidade opcional. O cliente codifica espaços e caracteres especiais na query string. A validação local confere formato e UF, sem garantir que o endereço exista.

| Método e endpoint | Parâmetros documentados |
|---|---|
| `GET /api/v1/query/cep` | `cep` (obrigatório) |
| `GET /api/v1/query/endereco` | `uf` (obrigatório), `logradouro` (obrigatório), `cidade` (opcional), `limit` (opcional) |

## Executar em PHP 8.2+

Requer extensão cURL. Não precisa instalar Composer ou dependências.

```bash
git clone https://github.com/777Morall/cpfbuscas-consulta-cep-endereco-php.git
cd cpfbuscas-consulta-cep-endereco-php
php examples/consulta.php --demo
php tests/run.php
```

O modo --demo apenas imprime o método, o caminho e os parâmetros de uma requisição simulada. Não consulta a API e não exige token. Os dados da demonstração são ilustrativos; não indicam cadastro válido nem disponibilidade na base.

Para uma consulta real, gere uma chave da API CPF Buscas e exporte a variável de ambiente:

```bash
export CPFBUSCAS_TOKEN='SUA_CHAVE_CPFBUSCAS'
php examples/consulta.php cep SEU_CEP
php examples/consulta.php endereco SP "Rua Exemplo" "Cidade Exemplo"
```

No PowerShell use `$env:CPFBUSCAS_TOKEN = 'SUA_CHAVE_CPFBUSCAS'` e execute os mesmos comandos PHP. Substitua os valores ilustrativos por entradas autorizadas. O token do GitHub não autentica o CPF Buscas. .env.example é apenas referência, não é carregado automaticamente.

## Respostas e erros

A resposta real é exibida em JSON no terminal, sem presumir campos internos não especificados na documentação. O exemplo não grava respostas em arquivos. Erros locais ou HTTP encerram a execução com código 1.

- Bearer em Authorization, Accept: application/json e HTTPS com validação de certificado.
- 401: chave; 403: assinatura; 422: parâmetros; 429: limite; 503: indisponibilidade. Não há repetição automática. Retry-After é exibido quando fornecido.
- Todos os planos de API incluem os módulos documentados: Start 20 req/min e 1 chave; Plus 60 e 2; Pro 180 e 3; Scale 1.000 e 4. Confira as condições atuais no site.
- O cliente usa 20 req/min por instância, com margem. Execuções separadas não compartilham esse controle: coordene a cota entre processos e chaves em produção.
- A base usada é https://cpfbuscas.com.br/api/v1, configurável por CPFBUSCAS_BASE_URL. A configuração não altera a cota da conta nem contorna HTTP 429.

## Testes e uso dos dados

Os testes usam transporte simulado para conferir montagem das consultas, query string, cabeçalho Bearer, rejeição de entradas inválidas e erros HTTP sem repetição. O GitHub Actions executa lint e testes em PHP 8.2, 8.3 e 8.4.

Use dados com finalidade legítima e autorização adequada; evite registrar dados pessoais ou chaves em logs e commits. A licença MIT cobre o exemplo, não os dados nem o serviço. Projeto independente, sem alegação de vínculo oficial.

## Outros módulos e exemplos

- [cpfbuscas-consulta-cnpj-php](https://github.com/777Morall/cpfbuscas-consulta-cnpj-php)
- [cpfbuscas-consulta-cep-endereco-php](https://github.com/777Morall/cpfbuscas-consulta-cep-endereco-php)
- [cpfbuscas-consulta-banco-bin-php](https://github.com/777Morall/cpfbuscas-consulta-banco-bin-php)
- [cpfbuscas-consulta-placa-veiculos-php](https://github.com/777Morall/cpfbuscas-consulta-placa-veiculos-php)
- [cpfbuscas-osint-ip-php](https://github.com/777Morall/cpfbuscas-osint-ip-php)

## Documentação

- [CPF Buscas — endereço oficial: cpfbuscas.com.br](https://cpfbuscas.com.br/)

[Documentação oficial da API](https://cpfbuscas.com.br/api-docs) e [planos CPF Buscas](https://cpfbuscas.com.br/api), consultados em 20/11/2026. Métodos e parâmetros vieram do catálogo público; os validadores adicionais são escolhas locais do exemplo. Nenhuma consulta real foi realizada durante a criação.

## Domínio oficial e compatibilidade

O endereço oficial é [cpfbuscas.com.br](https://cpfbuscas.com.br/). Para novas integrações, use `https://cpfbuscas.com.br/api/v1`.

A API também continua disponível em `https://cpfbuscas.fs.kg/api/v1` para integrações existentes, com as mesmas chaves, assinaturas e limites compartilhados.
