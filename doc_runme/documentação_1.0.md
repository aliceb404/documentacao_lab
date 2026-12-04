---
runme:
  id: 01M8A60DZENBXGPBACCA0BNFPN
  version: v3
---

# Runbook de Atualização e Testes — Imagem 2027

Este arquivo documenta passo a passo o processo de verificação, instalação, atualização e teste dos softwares da nova imagem dos laboratórios de informática do ICEN. Ele foi escrito de forma guiada para que qualquer estudante — mesmo do 1º semestre de Ciência da Computação — consiga acompanhar o que cada comando faz, o fluxo de interface e como validar cada ferramenta.

> **Lembrete geral:** em cada software, ao concluir a verificação, instalação/atualização ou teste, **anexar print aqui**.

---

## 0. Atualização do Sistema (Kubuntu)

- **Status:** Concluído
- **Versão Anterior:** `24.04.5`
- **Versão Atual:** `26.04.1`

Este programa foi instalado/atualizado utilizando os seguintes comandos: primeiro conferimos a versão atual do sistema, corrigimos eventuais pacotes pendentes ou quebrados, reiniciamos a máquina e aplicamos a atualização de pacotes e de versão do sistema.

```sh {"name":"kubuntu-check-before"}
lsb_release -a

```

```sh {"interactive":"true","name":"kubuntu-fix-packages"}
sudo dpkg --configure -a && sudo apt --fix-broken install -y
sudo dpkg --configure -a

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"kubuntu-reboot"}
sudo reboot

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"kubuntu-upgrade"}
sudo apt update && sudo apt full-upgrade -y
sudo do-release-upgrade

```

```sh {"name":"kubuntu-check-after"}
lsb_release -a

```

> __Teste e evidência:__ após a atualização, rodamos `lsb_release -a` para confirmar que o sistema subiu de `24.04.5` para `26.04.1`.
>
> - (verificação da versão do Kubuntu)
>    ![Versão Kubuntu](prints/versao_kubuntu.png).

---

## 1. Linguagens de Programação

### C - GCC

- **Status:** Atualizado
- **Versão Anterior:** `15.2.0`
- **Versão Atual:** `16.2.0`

Este programa foi instalado/atualizado utilizando os seguintes comandos: adicionamos o repositório `ppa:ubuntu-toolchain-r/test`, instalamos o `gcc-16` e `g++-16` e configuramos o `update-alternatives` para deixar a versão 16 como padrão.

```sh {"name":"gcc-check"}
gcc --version
gcc -m64 --version

```

```sh {"interactive":"true","name":"gcc-update"}
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
sudo apt update
sudo apt install -y gcc-16 g++-16
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-15 50 --slave /usr/bin/g++ g++ /usr/bin/g++-15
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-16 100 --slave /usr/bin/g++ g++ /usr/bin/g++-16

```

#### Teste (Hello World / validação em C)

Com a linguagem instalada/atualizada, podemos abrir o VS Code ou o terminal, criar um arquivo `hello.c` com o código abaixo, compilar com `gcc hello.c -o hello` e executar `./hello`. O resultado esperado é `Hello, world!` (ou `C (GCC) OK!` no teste automatizado).

```c {"excludeFromRunAll":"true","name":"gcc-hello-world"}
#include <stdio.h>

int main(void) {
    printf("Hello, world!\n");
    return 0;
}

```

> - (compilação e saída do programa em C).
>    ![print_c](prints/print_c.png)

```sh {"excludeFromRunAll":"true","name":"gcc-test"}
echo -e '#include <stdio.h>\n#include <assert.h>\nint main() {\n  assert(2 + 2 == 4);\n  printf("C (GCC) OK!\\n");\n  return 0;\n}' > /tmp/teste.c && gcc /tmp/teste.c -o /tmp/teste_c && /tmp/teste_c && rm /tmp/teste.c /tmp/teste_c

```

---

### C++ - G++

- **Status:** Atualizado (via `g++-16` na etapa do GCC)
- **Versão Anterior:** `13.3`
- **Versão Atual:** `16.2.0`

Este programa foi instalado/atualizado utilizando os seguintes comandos: registramos as alternativas do `g++` no sistema e definimos o `gcc-16` / `g++-16` como padrão.

```sh {"name":"gpp-check"}
g++ --version

```

```sh {"interactive":"true","name":"gpp-alternatives"}
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-15 50
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-16 100
sudo update-alternatives --config g++
sudo update-alternatives --set gcc /usr/bin/gcc-16

```

#### Teste (Hello World / validação em C++)

Com a linguagem instalada/atualizada, abrimos o VS Code (ou editor de preferência), criamos um arquivo `hello.cpp` com o código abaixo, compilamos com `g++ hello.cpp -o hello` e executamos `./hello`. O resultado esperado é `Hello, world!`.

```cpp {"excludeFromRunAll":"true","name":"gpp-hello-world"}
#include <iostream>

int main() {
    std::cout << "Hello, world!" << std::endl;
    return 0;
}

```

> - (compilação e saída do programa em C++).
>    ![print_c++](prints/print_g++.png)

```sh {"excludeFromRunAll":"true","name":"test-g++"}
echo '#include <iostream>
#include <vector>
#include <numeric>
int main() {
    std::vector<int> v = {1, 2, 3};
    return !(std::accumulate(v.begin(), v.end(), 0) == 6);
}' > /tmp/t.cpp && g++ -std=c++17 /tmp/t.cpp -o /tmp/t && /tmp/t && echo "G++: OK ($(g++ -dumpversion))" && rm /tmp/t.cpp /tmp/t

```

---

### Python

- **Status:** Instalado (mantido sem atualização para evitar quebra de bibliotecas consolidadas)
- **Versão Anterior:** `Python 3.14.4`
- **Versão Atual:** `Python 3.14.4`

Este programa já estava instalado e foi mantido na mesma versão para evitar incompatibilidade com bibliotecas consolidadas do sistema.

```sh {"name":"python3-check"}
python3 --version

```

#### Teste (Hello World / validação em Python)

Com a linguagem disponível, criamos um arquivo `hello.py` (no VS Code ou terminal) e executamos `python3 hello.py`. O resultado esperado é `Hello, world!`.

```python {"excludeFromRunAll":"true","name":"python3-hello-world"}
print("Hello, world!")

```

> - (execução do script Python).
> - ![teste python](prints/python.png)

```sh {"excludeFromRunAll":"true","name":"python3-test"}
python3 -c 'import sys; assert sys.version_info.major == 3; print(f"Python {sys.version.split()[0]} funcionando perfeitamente!")'

```

---

### Python (compatibilidade) - 3.10.x

- **Status:** Atualizado
- **Versão Anterior:** `3.10.12`
- **Versão Atual:** `3.10.16`

Este programa foi instalado/atualizado utilizando os seguintes comandos: instalamos as dependências de compilação, baixamos o código-fonte `Python-3.10.16.tar.xz` do site oficial do Python, compilamos e instalamos com `make altinstall` para não sobrescrever o `python3` principal do sistema.

```sh {"name":"python310-check"}
python3.10 --version

```

```sh {"interactive":"true","name":"python310-update"}
sudo apt update && sudo apt install -y build-essential curl libssl-dev zlib1g-dev libffi-dev \
&& cd /tmp && curl -O [https://www.python.org/ftp/python/3.10.16/Python-3.10.16.tar.xz](https://www.python.org/ftp/python/3.10.16/Python-3.10.16.tar.xz) \
&& tar -xf Python-3.10.16.tar.xz && cd Python-3.10.16 \
&& ./configure --enable-optimizations --prefix=/usr/local \
&& make -j$(nproc) && sudo make altinstall && hash -r \
&& python3.10 --version

```

#### Teste

Rodamos o comando abaixo para confirmar que o interpretador `python3.10` responde na versão `3.10.16` e imprime `Hello, world!` / `3.10.16 OK!`.

```sh {"excludeFromRunAll":"true","name":"python310-test"}
python3.10 -c 'import sys; assert sys.version.split()[0] == "3.10.16"; print("Hello, world! - 3.10.16 OK!")'

```

> - (verificação e teste do Python 3.10.16).
> - ![teste python terminal](prints/print_python310.png)

---

### Java - JDK

- **Status:** Instalado / Atualizado
- **Versão Anterior:** `openjdk 17.0.21.0.3 (2026-10-24)`
- **Versão Atual:** `25.0.5.1`

Este programa foi instalado/atualizado utilizando os seguintes comandos via `apt`, conferindo em seguida `java -version` e `javac -version`.

```sh {"interactive":"true","name":"java-update"}
sudo apt update && sudo apt install -y default-jdk && hash -r && java -version && javac -version

```

#### Teste (Hello World / validação em Java)

Com o JDK instalado, criamos um arquivo `Hello.java`, compilamos com `javac Hello.java` e rodamos com `java Hello`. O resultado esperado é `Hello, world!`.

```java {"excludeFromRunAll":"true","name":"java-hello-world"}
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}

```

> - ![teste java hello world](prints/print_java_hello.png)

```sh {"excludeFromRunAll":"true","name":"java-test"}
echo 'class T { public static void main(String[] a) { assert java.util.List.of(1,2).size() == 2; System.out.println("Java OK: " + System.getProperty("java.version")); } }' > /tmp/T.java && javac /tmp/T.java && java -ea -cp /tmp T && rm -f /tmp/T.java /tmp/T.class

```

> - (compilação e execução em Java via terminal).
> - ![teste java](prints/print_java.png)

---

### JavaScript - Node.js

- **Status:** Instalado / Atualizado
- **Versão Anterior:** `v22.22.1`
- **Versão Atual:** `v26.13.1`

Este programa foi instalado/atualizado utilizando os seguintes comandos: configuramos o repositório do NodeSource e instalamos o pacote `nodejs`.

```sh {"interactive":"true","name":"nodejs-update"}
curl -fsSL [https://deb.nodesource.com/setup_lts.x](https://deb.nodesource.com/setup_lts.x) | sudo -E bash - \
&& sudo apt install -y nodejs && hash -r && node -v

```

#### Teste

Com o Node.js instalado, podemos criar um arquivo `hello.js` com `console.log("Hello, world!")` e rodar `node hello.js`, ou executar um comando direto no terminal. O resultado esperado para o cálculo abaixo é `10 + 20 = 30`.

```sh {"name":"nodejs-test"}
node -e "const soma = 10 + 20; console.log('10 + 20 =', soma)"

```

> - Compilação e execução em JavaScript via terminal.
> - ![teste JavaScript](prints/print_nodejs.png)

---

## 2. Compiladores e Ferramentas de Desenvolvimento

### GNU Toolchain

- **Status:** Instalado
- **Versões (Antes / Depois):**
   - `GNU ld (GNU Binutils for Ubuntu) 2.46`
   - `GNU assembler (GNU Binutils for Ubuntu) 2.46`
   - `GNU gdb (Ubuntu 17.1-2ubuntu1) 17.1`
   - `GNU Make 4.4.1`
   - `ldd (Ubuntu GLIBC 2.43-2ubuntu2.7) 2.43`

Este conjunto de ferramentas foi verificado diretamente pelo terminal para checar o linker (`ld`), assembler (`as`), depurador (`gdb`), `make` e `ldd`.

```sh {"name":"gnu-toolchain-check"}
ld --version | head -n 1
as --version | head -n 1
gdb --version | head -n 1
make --version | head -n 1
ldd --version | head -n 1

```

> - **Anexar print aqui** (versões do GNU Toolchain).

---

### Pacotes Complementares GCC / Arquitetura

- **GCC 11.4.0:** Instalado
- **GCC 13.3.0:** Instalado
- **G++ 13.3.0:** Instalado
- **GCC Multilib:** Instalado
- __Suporte x86_64 amd:__ Instalado

Este bloco reúne os compiladores legados e o suporte multilib/arquitetura mantidos no ambiente.

```sh {"excludeFromRunAll":"true","name":"gcc-extras-test"}



```

> - **Anexar print aqui** (validação dos pacotes complementares).

---

### Clang, clang-format e clangd

- **Status:** Instalado / Atualizado
- **Versão Anterior:** `18.1.3` (`clang-format`, `clangd`)
- **Versão Atual:** `21.1.8` (`clang`, `clang-format`, `clangd`)

Este programa foi instalado/atualizado utilizando os seguintes comandos via `apt`, garantindo o compilador `clang`, o formatador de código `clang-format` e o servidor de linguagem `clangd`.

```sh {"name":"clang-check"}
clang --version
clang-format --version
clangd --version
apt policy clang clang-format clangd

```

```sh {"interactive":"true","name":"clang-install"}
sudo apt update && sudo apt install -y clang clangd clang-format

```

```sh {"name":"clang-test"}
cat << 'EOF' > /tmp/teste_clang.c
#include <stdio.h>
int main() {
    printf("Clang funcionando!\n");
    return 0;
}
EOF
clang /tmp/teste_clang.c -o /tmp/teste_clang && /tmp/teste_clang
rm -f /tmp/teste_clang.c /tmp/teste_clang

```

```sh {"name":"clang-format-test"}
echo 'int main(){printf("Olá\n");return 0;}' > /tmp/teste_fmt.c
clang-format /tmp/teste_fmt.c
rm -f /tmp/teste_fmt.c

```

> - Compilação e execução em Clang via terminal.
> - ![teste Clang](prints/print_clang_e_format.png)

---

## 3. IDEs

### Visual Studio Code

- **Status:** Instalado
- **Versão Anterior:**
- **Versão Atual:**

Este programa foi verificado e atualizado utilizando os comandos abaixo (`code --version`, `apt policy code` e atualização via `apt`).

```sh {"name":"vscode-check"}
code --version
which code
apt policy code

```

```sh {"interactive":"true","name":"vscode-update"}
sudo apt update && sudo apt install --only-upgrade -y code

```

#### Teste

Com o VS Code instalado, abrimos um arquivo de teste na interface gráfica para confirmar que a janela carrega normalmente. Após essa tela, você verá o editor aberto com o arquivo de teste; então podemos criar ou editar códigos normalmente.

```sh {"excludeFromRunAll":"true","name":"vscode-test"}
echo "Hello, world!" > /tmp/teste_vscode.txt && code /tmp/teste_vscode.txt

```

> - Execução do VS Code via terminal.
> - ![teste VS Code](prints/print_vscode_open.png)

---

### Apache NetBeans

- **Status:** Atualizado
- **Versão Anterior:** `21`
- **Versão Atual:** `32`

Este programa foi instalado/atualizado utilizando os seguintes comandos: removemos o pacote antigo via `apt` e instalamos o NetBeans via `snap --classic`.

```sh {"name":"netbeans-check"}
netbeans --version

```

```sh {"interactive":"true","name":"netbeans-update"}
sudo apt remove --purge -y apache-netbeans \
&& sudo snap install netbeans --classic \
&& netbeans --version

```

#### Teste (fluxo na interface do NetBeans)

Abra o Apache NetBeans, crie um novo projeto Java (`meutest`) e a classe `MeuTest` com o código abaixo. Após abrir a janela do projeto e rodar (`Run`), você verá a saída no console inferior; o resultado esperado é `Teste de cálculo: 10 + 25 = 35` e `BUILD SUCCESSFUL`.

```java {"excludeFromRunAll":"true"}
package meutest;

public class MeuTest {
    public static void main(String[] args) {
        System.out.println("=================================");
        System.out.println(" NetBeans funcionando com sucesso! ");
        System.out.println("=================================");
        int a = 10;
        int b = 25;
        int soma = a + b;
        System.out.println("Teste de cálculo: " + a + " + " + b + " = " + soma);
    }
}

```

> - Execução do NetBeans via terminal.
> - ![teste NetBeans](prints/print_netbeans.png)

---

### Code::Blocks

- **Status:** Instalado (não carece de atualização)
- **Versão Anterior:** `25.03`
- **Versão Atual:** `25.03`

Este programa já estava na versão `25.03` e foi conferido via `apt policy codeblocks`.

```sh {"name":"codeblocks-check"}
apt policy codeblocks

```

```sh {"excludeFromRunAll":"true","name":"codeblocks-test"}



```

> - **Anexar print aqui** (verificação e teste do Code::Blocks).

---

## 4. Editores

### Gedit

- **Status:** Instalado (já na versão atual)
- **Versão Anterior:** `48.1`
- **Versão Atual:** `48.1`

Este editor já estava na versão `48.1` e foi verificado pelo terminal. Ao abrir a janela gráfica do Gedit, você verá a área de edição de texto pronta para digitar e salvar arquivos.

```sh {"name":"gedit-check"}
gedit --version

```

```sh {"excludeFromRunAll":"true","name":"gedit-test"}
echo "Hello, world!" > /tmp/teste_gedit.txt && gedit /tmp/teste_gedit.txt &

```

> - Execução em Gedit via terminal.
> - ![teste Gedit](prints/print_gedit_open.png)

---

### Vim

- **Status:** Instalado (não precisa atualizar)
- **Versão Anterior:**
- **Versão Atual:**

Este editor de terminal já estava instalado sem necessidade de atualização.

```sh {"name":"vim-check"}
vim --version | head -n 1

```

```sh {"excludeFromRunAll":"true","name":"vim-test"}
vim -es -c 'put ="Hello, world!"' -c '1d' -c 'wq! /tmp/teste_vim.txt' > /dev/null 2>&1 && cat /tmp/teste_vim.txt && rm -f /tmp/teste_vim.txt

```

> - Execução em Vim via terminal.
> - ![teste Vim](prints/print_vim.png)

---

### Kate

- **Status:** Instalado (não precisa atualizar)
- **Versão Anterior:**
- **Versão Atual:**

Este editor do ambiente KDE já estava instalado sem necessidade de atualização.

```sh {"name":"kate-check"}
kate --version

```

```sh {"excludeFromRunAll":"true","name":"kate-test"}



```

> - **Anexar print aqui** (verificação e teste do Kate).

---

## 5. Desenvolvimento Web

### Node.js e npm

- **Status:**
- **Versão Anterior:** `Node.js 20.20.2` / `npm 10.8.2`
- **Versão Atual:**

Este programa foi verificado e atualizado utilizando os seguintes comandos via `apt`.

```sh {"name":"web-node-check"}
node --version
npm --version
apt policy nodejs npm

```

```sh {"interactive":"true","name":"web-node-update"}
sudo apt update && sudo apt install --only-upgrade -y nodejs

```

```sh {"name":"web-node-test"}
node -e "const soma = 10 + 20; console.log('10 + 20 =', soma)"

```

> **Resultado esperado:** `10 + 20 = 30`.
>
> - **Anexar print aqui** (versões e teste do Node.js / npm).

---

## 6. Banco de Dados

### MySQL Server

- **Status:**
- **Versão Anterior:** `8.0.45`
- **Versão Atual:**

Este programa foi verificado, instalado/atualizado e testado criando e removendo um banco temporário (`teste_lab`).

```sh {"name":"mysql-check"}
mysql --version
apt policy mysql-server
systemctl status mysql --no-pager

```

```sh {"interactive":"true","name":"mysql-install-update"}
sudo apt update && sudo apt install -y mysql-server

```

```sh {"interactive":"true","name":"mysql-test"}
sudo mysql -e "
CREATE DATABASE teste_lab;
USE teste_lab;> - **Anexar print aqui** (saída do teste do Docker Rootless).
CREATE TABLE alunos (id INT PRIMARY KEY AUTO_INCREMENT, nome VARCHAR(100));
INSERT INTO alunos (nome) VALUES ('Aluno Teste');
SELECT * FROM alunos;
DROP DATABASE teste_lab;
"

```

> - **Anexar print aqui** (serviço do MySQL ativo e saída do teste SQL).

---

### MySQL Workbench Community (64 bits)

- **Status:** Instalado via Snap
- **Versão Anterior:** Não instalado
- **Versão Atual:** `8.0.36` (`/snap/bin/mysql-workbench-community`)

Este programa foi instalado via `snap` e configurado com permissões e usuário dedicado (`kurumi`) para os alunos.

```sh {"name":"workbench-check"}
mysql-workbench --version
which mysql-workbench
dpkg --print-architecture

```

```sh {"interactive":"true","name":"workbench-install"}
sudo snap install mysql-workbench-community
sudo snap connect mysql-workbench-community:password-manager-service
sudo snap connect mysql-workbench-community:ssh-keys

```

```sh {"interactive":"true","name":"mysql-create-kurumi"}
sudo mysql -e "
CREATE USER IF NOT EXISTS 'kurumi'@'localhost' IDENTIFIED BY 'aluno123';
GRANT ALL PRIVILEGES ON *.* TO 'kurumi'@'localhost';
FLUSH PRIVILEGES;
"

```

```sh {"excludeFromRunAll":"true","name":"workbench-launch-x11"}
GDK_BACKEND=x11 mysql-workbench-community &

```

#### Fluxo na interface do MySQL Workbench

Após essa tela inicial do Workbench, você verá as conexões salvas; então iremos configurar a conexão __Banco Local (Aluno)__ apontando para `127.0.0.1:3306` com o usuário `kurumi` e senha `aluno123`. Se aparecer aviso de versão, clique em __Continue Anyway__ e, no editor SQL, execute `SELECT VERSION(), CURRENT_USER();`.

> - __Anexar print aqui__ (conexão configurada e consulta `SELECT VERSION(), CURRENT_USER();` executada no Workbench).

---

### XAMPP Control Panel

- **Status:**
- **Versão Anterior:**
- **Versão Atual:**

Para instalar o software quando necessário, deve-se acessar o site oficial do XAMPP, fazer o download do instalador para Linux x64, abrir no terminal com `sudo`, instalar com os comandos abaixo e testar o serviço (`http://localhost`).

```sh {"name":"xampp-check"}
ls /opt/lampp
/opt/lampp/lampp version
ls -l /opt/lampp/manager-linux*

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"xampp-install"}
chmod +x xampp-linux-x64-8.5.13-0-installer.run
sudo ./xampp-linux-x64-8.5.13-0-installer.run

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"xampp-start-status"}
sudo /opt/lampp/lampp start
sudo /opt/lampp/lampp status

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"xampp-phpmyadmin-config"}
sudo cp /opt/lampp/phpmyadmin/config.inc.php /opt/lampp/phpmyadmin/config.inc.php.bak

cat << 'EOF' | sudo tee /opt/lampp/phpmyadmin/config.inc.php
<?php
$cfg['blowfish_secret'] = 'LabComp02Ubuntu2604XamppSecretKey!';

$i = 0;
$i++;

$cfg['Servers'][$i]['auth_type'] = 'cookie';
$cfg['Servers'][$i]['host'] = '127.0.0.1';
$cfg['Servers'][$i]['port'] = '3306';
$cfg['Servers'][$i]['connect_type'] = 'tcp';
$cfg['Servers'][$i]['compress'] = false;
$cfg['Servers'][$i]['AllowNoPassword'] = false;

$cfg['UploadDir'] = '';
$cfg['SaveDir'] = '';
EOF

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"xampp-permissions-shortcut"}
echo "kurumi ALL=(ALL) NOPASSWD: /opt/lampp/lampp, /opt/lampp/manager-linux-x64.run" | sudo tee /etc/sudoers.d/xampp-lab
sudo chmod 0440 /etc/sudoers.d/xampp-lab
sudo visudo -c

cat << 'EOF' | sudo tee /usr/share/applications/xampp-control-panel.desktop
[Desktop Entry]
Name=XAMPP Control Panel
Comment=Iniciar e gerenciar Apache e serviços do XAMPP
Exec=sudo /opt/lampp/manager-linux-x64.run
Icon=/opt/lampp/htdocs/favicon.ico
Terminal=false
Type=Application
Categories=Development;WebDevelopment;
EOF

```

> - **Anexar print aqui** (status do XAMPP / página em `http://localhost`).

---

## 7. Container e DevOps

### Docker Engine, Buildx, Compose, Containerd e Rootless

- **Status:** Atualizado e Rootless ativado
- **Versão Anterior:** `Docker 27.3.1 (build ce12230)` | `Compose v2.29.7`
- **Versão Atual:** `Docker 29.10.0 (build fdd4b8e)` | `Compose v5.8.0`

Este programa foi instalado/atualizado utilizando os seguintes comandos: configuramos a chave e o repositório oficial do Docker, instalamos os pacotes `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin` e `docker-compose-plugin`, e ativamos o modo **Rootless**.

```sh {"name":"docker-check"}
docker --version && docker compose version

```

```sh {"interactive":"true","name":"docker-update"}
sudo apt update && sudo apt install -y ca-certificates curl gnupg \
&& sudo install -m 0755 -d /etc/apt/keyrings \
&& curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor --yes -o /etc/apt/keyrings/docker.gpg \
&& sudo chmod a+r /etc/apt/keyrings/docker.gpg \
&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null \
&& sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin \
&& hash -r && docker --version && docker compose version

```

```sh {"interactive":"true","name":"docker-rootless-setup"}
sudo apt update && sudo apt install -y uidmap dbus-user-session slirp4netns \
&& dockerd-rootless-setuptool.sh install \
&& systemctl --user enable --now docker \
&& docker context use rootless \
&& docker info | grep -i rootless

```

```sh {"excludeFromRunAll":"true","name":"docker-rootless-force"}
dockerd-rootless-setuptool.sh install --force \
&& systemctl --user enable --now docker \
&& docker context create rootless --description "Docker Rootless" --docker "host=unix://$XDG_RUNTIME_DIR/docker.sock" 2>/dev/null || true \
&& docker context use rootless \
&& docker info | grep -i rootless

```

```sh {"category":"","name":"rootless-teste"}
docker info 2>/dev/null | grep -q "rootless" && docker run --rm alpine true 2>/dev/null && echo "Docker Rootless: OK" || echo "Docker Rootless: Falhou ou não está configurado"

```

```sh {"name":"test-dockers"}
docker version --format 'Engine: {{.Server.Version}} | Containerd: {{range .Server.Components}}{{if eq .Name "containerd"}}{{.Version}}{{end}}{{end}}' && docker buildx version && docker compose version && docker run --rm hello-world | grep -i "Hello from Docker!"
```

```sh {"name":"test-docker-compose"}
mkdir -p /tmp/teste-compose && printf "services:\n  app:\n    image: alpine\n    command: echo 'Compose OK'\n" > /tmp/teste-compose/compose.yaml && docker compose -f /tmp/teste-compose/compose.yaml up --abort-on-container-exit && docker compose -f /tmp/teste-compose/compose.yaml down && rm -rf /tmp/teste-compose
```

```sh {"name":"test-docker-build"}
printf "FROM scratch\nCMD [\"echo\"]\n" | docker buildx build --load -t teste-buildx:ok - && docker rmi teste-buildx:ok
```

```sh {"name":"test-docker-rootless"}
docker run --rm alpine echo "Hello World from Docker Rootless" && docker info --format 'Ativo: Docker {{.ServerVersion}} | Modo: {{.SecurityOptions}} | Dir: {{.DockerRootDir}}'
Hello World from Docker Rootless

docker info | grep -E "Security Options|Docker Root Dir" && docker run --rm alpine id
```

> - Verificação de todos os Docker via terminal.
> - ![Verificação dos Docker](prints/print_dockers.png)

> - Execução Docker Compose via terminal.
> - ![Execução Docker Compose](prints/print_dockercompose.png)

> - Execução Docker Build via terminal.
> - ![Execução Docker Build](prints/print_dockerbuild.png)

> - Execução Docker Rootless via terminal.
> - ![Execução Docker Rootless](prints/print_dockerrootless.png)

---

## 8. Redes e Infraestrutura

### Cisco Packet Tracer

- **Status:** Instalado (já atualizado)
- **Versão Anterior:** `9.0.1`
- **Versão Atual:** `9.0.1`

Este programa já estava na versão `9.0.1` e foi conferido pela listagem de pacotes.

```sh {"name":"packettracer-check"}
dpkg -l | grep -i packettracer

```

```sh {"excludeFromRunAll":"true","name":"packettracer-test"}

dpkg -l | grep -i packettracer; which packettracer; packettracer &

```

![Execução Docker Build](prints/print_ciscopackettracer_terminal.png)

> - (verificação e teste do Cisco Packet Tracer).
> - ![Teste Cisco packettracer](prints/print_ciscoteste.png)
> - 

---

### Cisco Tracer Skills Assessment

- **Status:**
- **Versão Anterior:** 9.0.1
- **Versão Atual:** 9.0.1

```sh {"excludeFromRunAll":"true","name":"cisco-skills-test"}
Teste: Packettracer no terminal
Acessar options (logado)


```

> - ![Teste cisco skills](prints/print_ciscoskills.png)

Nessa seção, procure a opção Register
Se a opção estiver disponível:

- Verifique se aparece a opção de registro.
- Caso solicite, faça o registro utilizando sua conta Cisco Networking Academy.
- Se você tiver um arquivo de avaliação .pka, poderá abri-lo no Packet Tracer e verificar se a atividade carrega.

---

### Ferramentas de Terminal (OpenSSH Server, Net-Tools, VPNC)

- **Status:** Instalado (`vpnc` instalado; `openssh-server` e `net-tools` já atualizados)
- **Versão Anterior:** 1:10.2p1-2ubuntu3.8
- **Versão Atual:**

Este conjunto de ferramentas foi instalado/atualizado via `apt`, com ativação do serviço SSH e conferência de rede com `net-tools`.

```sh {"interactive":"true","name":"nettools-install"}
sudo apt update && sudo apt install -y vpnc network-manager-vpnc \
&& sudo apt install --only-upgrade -y openssh-server net-tools \
&& hash -r && vpnc --version | head -n 1

```

```sh {"interactive":"true","name":"ssh-enable-test"}
sudo systemctl enable --now ssh && sudo systemctl is-active ssh

```

```sh {"name":"nettools-test"}
ifconfig -s && netstat -tuln | head -n 5

```

Para verificar se os serviços foram instalados, reproduza os comandos abaixo:

> - dpkg -l | grep openssh-server
> - ssh -V
> - dpkg -l | grep net-tools
> - ifconfig --verison
> - dpkg -l | grep -i vpnc
> - vpnc --version
> - systemctl status ssh --no-pager

> - ![Teste de ferramentas](prints/print_ferramentas.png).

---

Comandos para verificar versões e se o ssh está ativo.
![Teste de ferramentas](prints/print_testesferramentas.png).

## 9. Controle de Versão

### Git

- **Status:** Instalado / Atualizado
- **Versão Anterior:**
- **Versão Atual:** `2.53+`

Este programa foi instalado/atualizado utilizando os seguintes comandos: adicionamos o PPA oficial do Git, instalamos a versão mais recente e rodamos um teste criando um repositório temporário e realizando um commit.

```sh {"name":"git-check"}
git --version

```

```sh {"interactive":"true","name":"git-update"}
sudo add-apt-repository -y ppa:git-core/ppa \
&& sudo apt update && sudo apt install -y git \
&& hash -r && git --version

```

```sh {"name":"git-test"}
WORKDIR=$(mktemp -d) && cd "$WORKDIR" \
&& git init -b main \
&& git config user.name "Teste" \
&& git config user.email "teste@exemplo.com" \
&& echo "Git 2.53+ operacional" > status.txt \
&& git add status.txt && git commit -m "commit de validação" \
&& git log -1 --oneline \
&& cd ~ && rm -rf "$WORKDIR"

```

> - ![Teste git](prints/print_gitteste.png).

---

### GitHub Desktop

- **Status:**
- **Versão Anterior:**
- **Versão Atual:**

Este programa foi instalado adicionando o repositório oficial do port para o sistema e instalando o pacote `github-desktop` via `apt`.

```sh {"name":"github-desktop-check"}
git --version && which github-desktop

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"github-desktop-install"}
wget -qO - [https://mirror.mwt.me/shiftkey-desktop/gpgkey](https://mirror.mwt.me/shiftkey-desktop/gpgkey) | gpg --dearmor | sudo tee /usr/share/keyrings/mwt-desktop.gpg > /dev/null
sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/mwt-desktop.gpg] [https://mirror.mwt.me/shiftkey-desktop/deb/](https://mirror.mwt.me/shiftkey-desktop/deb/) any main" > /etc/apt/sources.list.d/mwt-desktop.list'
sudo apt update
sudo apt install -y github-desktop

```

#### Teste (fluxo na interface do GitHub Desktop)

Após abrir o aplicativo com o comando abaixo, você verá a tela inicial do GitHub Desktop; então podemos fazer login ou clonar/criar um repositório para testar o fluxo visual.

```sh {"excludeFromRunAll":"true","name":"github-desktop-test"}
github-desktop &
```

> - ![Teste github](prints/print_github_terminal.png)

---

![Teste github aberto](prints/print_github_open.png)

## 10. Ferramentas Extras (utilizadas por alunos)

### R

- **Status:**
- **Versão Anterior:** `4.6.1`
- **Versão Atual:**

Este programa foi instalado/verificado com os pacotes `r-base` e `r-base-dev` via `apt` e testado com `Rscript`.

```sh {"name":"r-check"}
R --version

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"r-install"}
sudo apt update
sudo apt install -y r-base r-base-dev

```

```sh {"excludeFromRunAll":"true","name":"r-test"}
Rscript -e "cat('Versão ativa:', R.version.string, '\n'); print(mean(c(10, 20, 30)))"
Rscript -e "print(.libPaths())"

```

> - ![Teste R](prints/print_R.png)

---

### RStudio (IDE)

- **Status:**
- **Versão Anterior:**
- **Versão Atual:**

Para instalar o software, deve-se acessar o site oficial do RStudio / Posit (ou baixar o pacote `.deb` oficial), abrir no terminal com `sudo`, instalar com `apt` e testar abrindo a IDE e rodando um comando no console.

```sh {"name":"rstudio-check"}
which rstudio && rstudio --version

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"rstudio-install"}
wget -O /tmp/rstudio.deb "[https://rstudio.org/download/latest/stable/desktop/noble/rstudio-latest-amd64.deb](https://rstudio.org/download/latest/stable/desktop/noble/rstudio-latest-amd64.deb)"
sudo apt update
sudo apt install -y /tmp/rstudio.deb
rm -f /tmp/rstudio.deb

```

#### Teste (fluxo na interface do RStudio)

Após abrir o RStudio, você verá os painéis de console, ambiente e gráficos; então iremos executar `plot(1:10, main="Teste Lab")` no console para conferir a renderização do gráfico.

```sh {"excludeFromRunAll":"true","name":"rstudio-test"}
rstudio &
```

![Teste Rstudio terminal](prints/print_rstudio_terminal.png)

> - ![Teste Rstudio open](prints/print_rstudio_open.png)

---

### Eclipse

- **Status:**
- **Versão Anterior:**
- **Versão Atual:**

Este programa foi instalado via `snap` com `--classic`.

```sh {"name":"eclipse-check"}
which eclipse && snap list | grep -i eclipse && ls -la /opt | grep -i eclipse

```

```sh {"excludeFromRunAll":"true","interactive":"true","name":"eclipse-install"}
sudo snap install eclipse --classic

```

#### Teste (fluxo na interface do Eclipse)

Após essa tela de seleção de *Workspace* do Eclipse, você verá a escolha da pasta de trabalho; então iremos confirmar/criar o workspace para abrir a IDE.

```sh {"excludeFromRunAll":"true","name":"eclipse-test"}
eclipse &
```

![Teste eclipse](prints/print_eclipse_terminal.png)

> - ![Teste eclipse open](prints/print_eclipse_open.png)

---

### IntelliJ IDEA Community

- **Status:**
- **Versão Anterior:**
- **Versão Atual:**

Este programa foi instalado via `snap` com `--classic`

```sh
intellij-idea-community &
```

> - ![Teste Intellij open](prints/print_intellij_open.png)

> - ![Teste Intellij open](prints/print_intellij_terminal.png)