node{
stage('BUILD'){
git branch:'main',url:'https://github.com/Ksai-24/devexam.git'
}
stage('run'){
sh 'javac hello.java'
}
stage('test'){
sh 'java hello'
}
}
