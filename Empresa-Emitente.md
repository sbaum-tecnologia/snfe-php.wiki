# **Criar Empresa**

Neste exemplo iremos criar uma nova empresa.

Usar o putenv para setar o TOKEN do SNFe:

`putenv('SNFE_TOKEN=XXX');`

`putenv('SNFE_TOKEN_SECRET=YYYY');`

É necessário criar o serviço para comunicação com a API:

`$ServiceEmpresas = new SNFe\Empresas();`

Para criar a Empresa o SNFe espera uma array com os seguintes dados:

`$empresaNova = [`
    `'razao_social'=>'',`
    `'nome_fantasia'=>'',`
    `'cnpj'=>'12.345.678/0001-90',`    
    `'endereco'=>'',`
    `'numero'=>'',`
    `'complemento'=>'',`
    `'bairro'=>'',`
    `'cidade'=>'',`
    `'estado'=>'',`
    `'cep'=>'',`
    `'responsavel_nome'=>'XXXXXXXXXXXXXX',`
    `'responsavel_email'=>'xx@xx.com',`
    `'responsavel_telefone'=>'(99)9999-9999',`
`];`

São obrigatórios os campos CNPJ, RESPONSAVEL_NOME, RESPONSAVEL_EMAIL, RESPONSAVEL_TELEFONE. Caso não sejam enviados os demais campos o SNFe irá buscar estes dados no cadastro da SRF.

`$ret = $ServiceEmpresas->create(['data'=>$empresaNova]);`

Em caso de sucesso a API irá retornar o objeto criado com a ID. A ID será necessário nos demais processos de emissão dos documentos fiscais. No caso de o SNFe ter que buscar os dados no cadastro da SRF, este objeto ainda não terá todos os dados preenchidos. Em caso falha a API levantará uma exceção.

# **Criar Certificado**

A API trabalha com o certificado tipo A1 e para a emissão dos documentos fiscais precisamos criar o certificado e após isto vincular a empresa. Um certificado pode ser vinculado a mais de uma empresa (Matriz e Filiais), por isto a API faz a criação em dois passos.

É necessário criar o serviço para comunicação com a API: 

`$ServiceCertificados = new SNFe\Certificados();`