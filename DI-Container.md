以下は、PythonでのインメモリとDynamoDBを切り替えるDIコンテナのサンプルコードです。この例では、依存性注入（DI）パターンを使用して、クラス（DataStore）のコンストラクターに、使用するデータストアのインスタンスを渡します。DIコンテナとして、 injector モジュールを使用します。

python
Copy code
import boto3
from typing import List
from injector import Binder, Injector, Module, provider

class DataStore:
    def get_items(self) -> List[str]:
        pass

class InMemoryDataStore(DataStore):
    def __init__(self):
        self.data = []

    def get_items(self) -> List[str]:
        return self.data

class DynamoDBDataStore(DataStore):
    def __init__(self):
        self.table_name = 'my-table'
        self.client = boto3.client('dynamodb')

    def get_items(self) -> List[str]:
        response = self.client.scan(TableName=self.table_name)
        items = response['Items']
        return [item['value']['S'] for item in items]

class DataStoreModule(Module):
    def __init__(self, use_dynamo: bool):
        self.use_dynamo = use_dynamo

    def configure(self, binder: Binder) -> None:
        if self.use_dynamo:
            binder.bind(DataStore, to=DynamoDBDataStore)
        else:
            binder.bind(DataStore, to=InMemoryDataStore)

class Service:
    @provider
    def provide_items(self, data_store: DataStore) -> List[str]:
        return data_store.get_items()

# インメモリストアを使用する場合の例
injector = Injector(modules=[DataStoreModule(use_dynamo=False)])
service = injector.get(Service)
items = service.provide_items()

# DynamoDBストアを使用する場合の例
injector = Injector(modules=[DataStoreModule(use_dynamo=True)])
service = injector.get(Service)
items = service.provide_items()
このコードでは、 DataStoreModule クラスを使用して、 DataStore インスタンスをDIコンテナにバインドしています。 DataStoreModule は、 use_dynamo フラグに基づいて、 DataStore インターフェースを実装した InMemoryDataStore または DynamoDBDataStore クラスをDIコンテナにバインドします。そして、 Service クラスには、 DataStore インスタンスをコンストラクターに注入するために、 @provider アノテーションを使用します。 Service クラスの provide_items メソッドは、 DataStore インスタンスの get_items メソッドを使用して、それぞれのデータストアからアイテムのリストを取得しています。

このように、DIコンテナを使用することで、依存性の注入を自動化し、コンポーネント間の依存関係を管理できます。また、DIコンテナを使用すること