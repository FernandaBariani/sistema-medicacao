# sistema-medicacao
Sistema para controle de medicação de pacientes. Projeto em desenvolvimento.

## O que o sistema guarda

### Paciente
- nome
- cpf
- data de nascimento
- telefone
- endereço
- peso
- altura
- alergias
- doenças crônicas

### Médico
- nome
- crm
- especialidade

### Medicamento
- nome comercial
- princípio ativo
- concentração
- forma farmacêutica
- fabricante

### Prescrição
- paciente
- médico
- medicamento
- internação (opcional)
- dose
- frequência
- duração
- via de administração
- indicação
- data da prescrição
- data de início

### Medicamento em uso (uso contínuo)
- paciente
- medicamento
- dose
- frequência
- desde quando usa
- quem prescreveu (opcional)
- observação

### Leito
- número
- setor
- tipo
- situação

### Internação
- paciente
- leito
- data e hora de entrada
- motivo da internação
- médico responsável
- data e hora da alta
- situação (internado / alta / transferido)

## Regras do sistema
- Só é possível internar um paciente em um leito livre
- Ao internar, o leito fica ocupado
- Na alta, o leito vai para higienização
- Após a higienização, o leito volta a ficar livre
