# LISTAR STACK CLOUDFORMATION FILTRO POR NOMBRE DEL STACK
	aws cloudformation list-stacks | grep -i StackName| grep -i <NAME>

# LISTAR DATOS ACCOUNTNAME - STACKNAME CLOUDFORMATION
	A=$(aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE | grep -i StackName | grep -i <NAME>);B=$(aws iam list-account-aliases | grep bco) ; echo "$B - $A"

# OBTENER ARN DEL WEBACL ESPECIFICO AMBIENTES
	aws wafv2 list-web-acls  --scope REGIONAL --o json --query 'WebACLs[*].[Name,ARN]' --output text|grep FMManagedWebACLV2-ACLS-Regional2-DevQa | awk '{print $2}'

# OBTENER ARN DEL WEBACL ESPECIFICO TODOS
	aws wafv2 list-web-acls  --scope REGIONAL --o json --query 'WebACLs[*].[Name,ARN]' --output text|grep FMManagedWebACLV2-ACLS-Regional2 | awk '{print $2}'

# OBTENER STACK EN CLOUDFORMATION POR ESTADO
	A=$(aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE | grep -i StackName | grep -i imperva); echo "$A"

# ELIMINAR NAMESPACE EN TERMINATING

## 1. Ejecutar:
        kubectl get ns <name> -o yaml > <name>.yaml
## 2. Editar y eliminar finalizers del archivo
        vi <name>.yaml
## 3. Ejecutar:
        kubectl proxy

Abrir otra terminal y en la misma ubicación donde creó el archivo ejecutar:

        curl -H "Content-Type: application/yaml" -X PUT --data-binary @<name>.yaml http://127.0.0.1:8001/api/v1/namespaces/<name>/finalize 