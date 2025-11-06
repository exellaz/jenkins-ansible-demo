pipeline {
    agent any

    stages {
        stage('PRE-CHECK') {
            steps {
                sh 'echo "--- Checking if file exists. It should not. ---"'
                sh 'cat /tmp/ansible_test.txt || true'
            }
        }

        stage('RUN ANSIBLE') {
            steps {
                sh 'echo "--- Running Ansible Playbook to create the file ---"'
                // Jenkins calls Ansible
                sh 'ansible-playbook -i inventory.ini playbook.yml'
            }
        }

        stage('VERIFY') {
            steps {
                sh 'echo "--- Verifying the file was created by Ansible ---"'
                sh 'cat /tmp/ansible_test.txt'
            }
        }
    }
}
