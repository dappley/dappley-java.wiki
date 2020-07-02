# Java SDK
Java SDK提供了接入功能：钱包地址生成、导入；账户未花费交易及余额查询；交易转账功能（与链节点通信）等。

## 初始化

项目接入SDK后，需在Application中调用初始化代码，且应当仅调用一次，例如SpringBoot框架中应在SpringBootApplication中调用init函数。

> com.dappley.java.sdk.Dappley#init(DataMode dataMode) 

方法参数dataMode取值有Dappley.DataMode.REMOTE_ONLINE或Dappley.DataMode.LOCAL_STORAGE。

其中：
- DataMode.REMOTE_ONLINE表示应用端不存储链相关的数据，所有数据以远程在线节点数据为准；
- DataMode.LOCAL_STORAGE表示使用本地数据库存储Block相关的数据，在余额查询和构建交易数据体的时候也会优先使用本地数据库的数据本地数据模式的代码尚未开发完成，建议使用REMOTE_ONLIN远程数据模式。

初始化示例：

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        Dappley.init(Dappley.DataMode.REMOTE_ONLINE);
    }
}
```
使用DataMode.REMOTE_ONLINE时，需要在本地添加区块链通信节点信息配置文件，一般来说在项目src目录下的resources资源文件夹中。具体为：
1. 在项目中资源文件夹内新建文件server.conf（文件名必须一致）
2. 在server.conf中填入节点信息。

节点信息模板：

```json
[
    {
        "host": "192.168.1.61",
        "port": 50051
    },
    {
        "host": "192.168.1.182",
        "port": 50051
    }
]
```
节点配置信息内容为JSON格式，不支持添加注释或修改数值类型。


## API

### 创建钱包

> com.dappley.java.sdk.Dappley#createWallet()

支持随机生成12个单词的助记词组，并生成相应的公私钥、钱包地址address：

```java
Wallet wallet = Dappley.createWallet();
```
如需指定助记词为中文简体/繁体，可以传入语言参数（默认为英文）：
```java
Wallet wallet = Dappley.createWallet(MnemonicLanguage.ZH_CN);
Wallet wallet = Dappley.createWallet(MnemonicLanguage.ZH_TW);
```
助记词组为12个单词组成，中间有11个空格。开发者应当提醒用户正确存储助记词、私钥信息，如有必要，应让用户确认生成钱包操作，比如：将助记词打乱让用户重新排序、让用户复写私钥的前N位等方式，以确认用户操作谨慎、有效。

钱包基础信息管理需要开发者自行完成，SDK中提供了钱包加密、解密的接口，可供开发者使用，切勿将钱包信息明文存储在数据库中。

### 从助记词恢复钱包

> com.dappley.java.sdk.Dappley#importWalletFromMnemonic(String mnemonic)

支持从助记词组恢复钱包数据，并生成相应的公私钥、钱包地址address：

```java
String mnemonic = "figure light wasp oil buzz method comic jewel mammal vendor ceiling adapt";
Wallet wallet = Dappley.importWalletFromMnemonic(mnemonic);
log.info("wallet: " + wallet.toString());
```
如需指定助记词的语言类型，可以传入语言参数MnemonicLanguage（默认为英文），简体中文：
```java
String mnemonic = "剂 束 彼 硝 酵 内 埃 胎 闭 简 称 互";
wallet = Dappley.importWalletFromMnemonic(mnemonic, MnemonicLanguage.ZH_CN);
log.info("wallet: " + wallet.toString());
```
繁体中文：
```java
String mnemonic = "擊 積 碼 檢 特 拒 陶 角 爾 床 繼 那";
wallet = Dappley.importWalletFromMnemonic(mnemonic, MnemonicLanguage.ZH_TW);
log.info("wallet: " + wallet.toString());
```
### 从私钥恢复钱包

> com.dappley.java.sdk.Dappley#importWalletFromPrivateKey(String privateKey)

支持从私钥恢复钱包数据,私钥的格式为16进制字符串。注意，从私钥恢复的钱包数据后续将无法使用及备份助记词，即不支持由私钥推导助记词。

```java
String privateKey = "7b6b69332e1877c00004121d9dfeab55fb12bf1b3f74b1a5ef7635c0c48d6b1d";
Wallet walletPrivate = Dappley.importWalletFromPrivateKey(privateKey);
log.info("walletPrivate: " + walletPrivate.toString());
```

### 验证钱包地址有效性

> com.dappley.java.sdk.Dappley#validateAddress(String address)

对传入的地址有效性进行校验，当返回值为true时表示该地址符合Dappley公链用户地址规范。

该接口主要应用在账户间转账时，对用户输入的收款账户地址进行初步校验。

```java
String address = "dZMupn1PaT2yJW9t9BFJjHMszWXwKWmBzX";
boolean isAddress = Dappley.validateAddress(address);
log.info("isAddress: " + isAddress);
```
### 验证合约地址有效性

> com.dappley.java.sdk.Dappley#validateContractAddress(String address)

对传入的地址有效性进行校验，当返回值为true时表示该地址符合Dappley公链合约地址规范。

该接口主要应用在智能合约调用时，对智能合约地址进行初步校验。

```java
String contractAddress = "cXuhH7BZKHuMAGtLkqyzGZWSBBSWqm19KY";
boolean isContractAddress = Dappley.validateContractAddress(contractAddress);
log.info("isContractAddress: " + isContractAddress);
```
### 公钥hash转钱包地址

> com.dappley.java.sdk.Dappley#publicKeyToAddress(byte[] pubKeyHash)

个别场景中需要将UTXO中的账户地址进行显示时，可使用本接口将publicKeyHash转换为address。

### 查询账户余额

> com.dappley.java.sdk.Dappley#getWalletBalance(String address)

对当前地址在链中的余额进行查询，返回值为BigInteger对象。

```java
String address = "dZMupn1PaT2yJW9t9BFJjHMszWXwKWmBzX";
BigInteger balance = Dappley.getWalletBalance(address);
log.info("balance: " + balance.toString());
```

### 查询多个账户余额

> com.dappley.java.sdk.Dappley#getWalletBalances(List<Wallet> wallets)

支持对一组钱包进行余额查询，查询后的余额将存放入钱包的balance属性中。

```java
List<Wallet> walletList = new ArrayList<>(2);
walletList.add(Dappley.createWallet());
walletList.add(Dappley.createWallet());
walletList = Dappley.getWalletBalances(walletList);
log.info("walletList: " + walletList.toString());
```
### 查询账户UTXO

> com.dappley.java.sdk.Dappley#getUtxos(String address, int pageIndex, int pageSize)

支持按账户查询UTXO列表信息，在必要的场合可以调用本接口展示账户余额详情。

```java
String address = "dastXXWLe5pxbRYFhcyUq8T3wb5srWkHKa";
List<Utxo> utxos = Dappley.getUtxos(address, 1, 10);
log.info("utxos size:" + utxos.size());
```
返回值为Utxo列表，包含交易id、公钥hash、数量和索引值。

### 普通转账交易

> com.dappley.java.sdk.Dappley#sendTransaction(String fromAddress, String toAddress, BigInteger amount, BigInteger privateKey, BigInteger tip)

从fromAddress向toAddress进行定额转账，其中：
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用，目前还未做限制.

```java
String from = "dastXXWLe5pxbRYFhcyUq8T3wb5srWkHKa";
String to = "dW9JqNxJ4T39MmTPx5imuS1LopsGzrXj9X";
BigInteger amount = new BigInteger("1");
BigInteger tip = new BigInteger("1");
BigInteger privateKey = new BigInteger("300c0338c4b0d49edc66113e3584e04c6b907f9ded711d396d522aae6a79be1a", 16);
SendTxResult sendTxResult = Dappley.sendTransaction(from, to, amount, privateKey, tip);
if (sendTxResult != null) {
    log.info("sendTransaction isSuccess:" + sendTxResult.isSuccess());
} else {
    log.info("sendTransaction failed");
}
```

返回值为true时表示转账成功。由于转账提交至链节点后，还需经过验证及打包阶段，其耗时不可评测，因此，接口中的转账成功仅代表数据已提交至链节点，余额及收款账户中可能不会及时发生变化，开发者需要做好用户端的信息提示。

转账过程可能会受到网络通信影响，建议做好异常处理。

### 智能合约交易
> com.dappley.java.sdk.Dappley#sendTransactionWithContract(String fromAddress, String contractAddress, BigInteger fee, BigInteger privateKey, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contract)

从fromAddress调用contract，其中：
- contractAddress为合约地址;
- contract为合约调用内容;
- fee为转账费用，指由fromAddress转入合约账户的代币;
- tip为交易费用，目前还未做限制;
- gasLimit为合约执行预计需要燃烧的Gas最大量;
- gasPrice为合约执行使用的Gas单价.

一个使用步数兑换代币的合约调用示例：
```java
String from = "dastXXWLe5pxbRYFhcyUq8T3wb5srWkHKa";
String toContract = "cXuhH7BZKHuMAGtLkqyzGZWSBBSWqm19KY";
BigInteger fee = new BigInteger("1");
BigInteger tip = new BigInteger("1");
BigInteger gasLimit = new BigInteger("30000");
BigInteger gasPrice = new BigInteger("1");
BigInteger privateKey = new BigInteger("300c0338c4b0d49edc66113e3584e04c6b907f9ded711d396d522aae6a79be1a", 16);
String contract = "{\"function\":\"record\",\"args\":[\"%s\",\"%d\"]}";
contract = String.format(contract, from, 1);
SendTxResult sendTxResult = Dappley.sendTransactionWithContract(from, toContract, fee, privateKey, tip, gasLimit, gasPrice, contract);
if (sendTxResult != null) {
    log.info("sendTransactionWithContract isSuccess:" + sendTxResult.isSuccess());
    log.info("sendTransactionWithContract contractAddress:" + sendTxResult.getGeneratedContractAddress());
} else {
    log.info("sendTransactionWithContract failed");
}
```
如果contract内容为合约部署脚本，且合约能够部署成功，则发送合约交易的返回值SendTxResult将会包含generatedContractAddress，即所部属合约在链中对应的合约账户地址。而普通合约交易返回值中generatedContractAddress则为空。

### 注册钱包地址

> com.dappley.java.sdk.Dappley#addAddress(String address)

应用采用Dappley.DataMode.LOCAL_STORAGE模式时，新增钱包地址时应通知此接口，以及时下载相应的交易、余额数据。

```java
Dappley.addAddress(wallet.getAddress());
```

通常在用户创建新钱包、导入钱包时调用addAddress接口。

### 移除钱包地址

> com.dappley.java.sdk.Dappley#removeAddress(String address)

应用采用Dappley.DataMode.LOCAL_STORAGE模式时，移除旧钱包地址时应通知此接口，以及时删除关联的交易、余额数据，释放存储空间。

```java
Dappley.removeAddress(wallet.getAddress());
```

### 钱包加密存储

> com.dappley.java.sdk.Dappley#encryptWallet(Wallet wallet, String password)

应用存储钱包数据时，应采用加密的方式以保证秘钥、助记词等形式不会明文存储，Dappley Java SDK提供了AES加密方法加密接口，可以直接将钱包助记词和私钥加密成易于存储的字符串数据，开发者在外存或数据库中保存好加密后的钱包信息即可。

password建议让用户实时输入，并且password本身不应在设备上存储，这样才能充分降低已加密的钱包信息被破解的风险。

### 钱包数据解密

> com.dappley.java.sdk.Dappley#decryptWallet(Wallet wallet, String password)

应用调用此接口可将已加密的钱包数据恢复成Wallet对象。方法参数：

1. wallet: 由encryptWallet接口加密后生成的钱包对象，其中钱包和私钥字段为空，钱包和私钥已加密数据字段一般有内容；
2. password: 应与encryptWallet接口中的password保持一致。

返回值（钱包内的私钥或助记词）可能有两种类型：

1. null: 表示password不正确，无法解密；
2. not null value: 表示password正确，信息已解密成功。

使用示例：

```java
String mnemonic = "figure light wasp oil buzz method comic jewel mammal vendor ceiling adapt";
Wallet wallet = Dappley.importWalletFromMnemonic(mnemonic);
// encrypt wallet
wallet = Dappley.encryptWallet(wallet, "123456");
log.info("encrypted wallet: " + wallet.toString());
// decrypt wallet
wallet = Dappley.decryptWallet(wallet, "123456");
log.info("decrypted wallet: " + wallet.toString());
```

### 评估合约执行所需的Gas用量

> com.dappley.java.sdk.Dappley#estimateGas(String fromAddress, BigInteger privateKey, String contractAddress, String contract)

评估智能合约执行过程中消费的Gas数量，返回值仅是模拟执行时的用量，一般情况下与正式执行时的用量没有偏差，为保证合约能够顺利执行，建议传入比评估值更高的GasLimit。

```java
String from = "dastXXWLe5pxbRYFhcyUq8T3wb5srWkHKa";
String toContract = "cWU5kmWy6iXVPkgvpegdLzS9ahinouUnue";
BigInteger privateKey = new BigInteger("300c0338c4b0d49edc66113e3584e04c6b907f9ded711d396d522aae6a79be1a", 16);
String contract = "{\"function\":\"put_sign\",\"args\":[\"key\",\"value\"]}";
contract = String.format(contract, from, 10);
BigInteger gasLimit = Dappley.estimateGas(from, privateKey, toContract, contract);
if (gasLimit != null) {
    log.info("gasLimit: " + gasLimit.toString());
} else {
    log.info("estimateGas failed");
}
```

通常在智能合约交易构建时调用estimateGas接口来评估Gas大概的用量，然后将返回值gasLimit作为构建智能合约交易的参数GasLimit。

### 查询Gas单价

> com.dappley.java.sdk.Dappley#getGasPrice()

查询当前时间区块链中的Gas单价。

```java
BigInteger gasPrice = Dappley.getGasPrice();
if (gasPrice != null) {
    log.info("gasPrice: " + gasPrice.toString());
} else {
    log.info("getGasPrice failed");
}
```

通常在智能合约交易构建时调用getGasPrice接口来查询当前的GasPrice，然后将返回值作为构建智能合约交易的参数GasPrice。

### 查询合约内存储的数据

> com.dappley.java.sdk.Dappley#contractQuery(String contractAddress, String key, String value)

查询存储在合约中的数据，所传入的合约地址需支持数据存储（否则查询不到数据）。在下面的示例中，已提前将数据通过合约的put方法存入区块链中，合约查询示例如：

```java
String contractAddress = "cWU5kmWy6iXVPkgvpegdLzS9ahinouUnue";
String key = "file-name";
String value = "SHA-1-sign";
ContractQueryResult contractQueryResult = Dappley.contractQuery(contractAddress, key, null);
log.info("contractQuery1: resultKey: " + contractQueryResult.getResultKey() + ",resultValue:" + contractQueryResult.getResultValue());
contractQueryResult = Dappley.contractQuery(contractAddress, null, value);
log.info("contractQuery2: resultKey: " + contractQueryResult.getResultKey() + ",resultValue:" + contractQueryResult.getResultValue());
contractQueryResult = Dappley.contractQuery(contractAddress, key, value);
log.info("contractQuery3: resultKey: " + contractQueryResult.getResultKey() + ",resultValue:" + contractQueryResult.getResultValue());
```

支持的查询方式有两种：

- 传入了key，则按照key进行查询；
- 传入了value，没有传key，则按照value查询。

返回值ContractQueryResult包含了resultKey/resultValue字段，如果某个字段为空，则表示相应的数据在链中不存在。


## 开发者Demo
[钱包Java SDK](https://github.com/dappley/dappley-java/tree/master/java/DappleyJavaSdk)项目包含了dappley-java-sdk提供的接口使用示例java-sdk-demo，开发者可以下载项目进行体验。