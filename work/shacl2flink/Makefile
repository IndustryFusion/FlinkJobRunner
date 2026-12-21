#
# Copyright (c) 2026 IndustryFusion Foundation
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

SHACL:= ../kms/shacl.ttl
SHACL_NORMALIZED := ../kms/shacl_normalized.ttl
KNOWLEDGE := ../kms/knowledge.ttl
MODEL := ../kms/model-instance.jsonld
PYTHON := python3
LINTER := flake8
PIP := pip
OUTPUTDIR := output
SQLITEDB := $(OUTPUTDIR)/database.db
SQLITE3 := sqlite3
HELM_DIR := ../helm/charts/shacl
NAMESPACE := iff
ONTDIR := ../kms/ontology
CHECKPOINT ?= false
COMMON_CONFIG_FILE = ../helm/common.yaml
# Use $(shell ...) to execute commands during make evaluation and yq v3 syntax
FLINK_DATABASE := $(shell yq r $(COMMON_CONFIG_FILE) 'flink.db.name')
FLINK_DB_TEAM := $(shell yq r $(COMMON_CONFIG_FILE) 'db.teamId')
FLINK_DB_POSTFIX := $(shell yq r $(COMMON_CONFIG_FILE) 'db.clusterSvcPostfix')
FLINK_DATABASE_SERVICE := $(FLINK_DB_TEAM)-$(FLINK_DB_POSTFIX)
FLINK_DATABASE_PORT := $(shell yq r $(COMMON_CONFIG_FILE) 'db.svcPort')
FLINK_DATABASE_USER_NAME := $(shell yq r $(COMMON_CONFIG_FILE) 'flink.db.writeUser')
FLINK_DATABASE_USER := $(shell echo $(FLINK_DATABASE_USER_NAME) | tr '_' '-')

# Conditionally set CHECKPOINTVAR based on CHECKPOINT
ifeq ($(CHECKPOINT), true)
    CHECKPOINTSWITCH = -p
else
    CHECKPOINTSWITCH =
endif

# Conditionally set NOROCKSDBVAR based on NOROCKSDB
ifeq ($(NOROCKSDB), true)
    NOROCKSDBSWITCH = -d
else
    NOROCKSDBSWITCH =
endif

sqlite_files = $(OUTPUTDIR)/core.sqlite $(OUTPUTDIR)/ngsild.sqlite $(OUTPUTDIR)/rdf.sqlite $(OUTPUTDIR)/ngsild-models.sqlite $(OUTPUTDIR)/shacl-validation.sqlite

build: $(SHACL) $(KNOWLEDGE $(MODEL)
	@echo Build tables
	$(PYTHON) create_rdf_table.py $(KNOWLEDGE) $(KAFKA_TOPICS)
	$(PYTHON) create_core_tables.py
	${PYTHON} create_udfs.py
	$(PYTHON) create_ngsild_tables.py $(KAFKA_TOPICS)
	$(PYTHON) create_ngsild_models.py $(SHACL) $(KNOWLEDGE) $(MODEL)
	$(PYTHON) shacl_normalization.py $(SHACL) $(SHACL_NORMALIZED)
	$(PYTHON) create_sql_checks_from_shacl.py $(CHECKPOINTSWITCH) $(NOROCKSDBSWITCH) $(SHACL_NORMALIZED) $(KNOWLEDGE)

helm: export IFF_HELM=true
helm: build submit-postgres-tables
	mkdir -p ${HELM_DIR}
	rm -rf ${HELM_DIR}/templates 
	cp -rf ${OUTPUTDIR} ${HELM_DIR}/templates
	rm -f ${HELM_DIR}/templates/*.sqlite ${HELM_DIR}/templates/*.postgres ${HELM_DIR}/templates/core.yaml ${HELM_DIR}/templates/knowledge.yaml ${HELM_DIR}/templates/rdf-maps.yaml
	rm -f ${HELM_DIR}/templates/shacl-constraints*.yaml
	cp Chart.yaml ${HELM_DIR}

test: requirements-dev.txt
	$(PYTHON) -m pytest --cov . --cov-fail-under=80

lint: requirements-dev.txt
	$(LINTER)

setup: requirements.txt setup-dev
	$(PIP) install -r requirements.txt
	echo ".headers on" > ~/.sqliterc
	echo ".mode column" >> ~/.sqliterc
	echo ".load /usr/lib/sqlite3/pcre2.so" >> ~/.sqliterc

# update-rdf-cm: delete-rdf-cm
# 	kubectl -n $(NAMESPACE) create -f output/rdf-maps.yaml
# 	rm -f ${HELM_DIR}/templates/rdf-maps.yaml

#  delete-rdf-cm:
# 	kubectl -n $(NAMESPACE) delete configmap -l "shacl-data"="rdf-configmap"


setup-dev: requirements-dev.txt
	$(PIP) install -r requirements-dev.txt

test-sqlite:
	@echo Test with sqlite
	cat $(sqlite_files) | $(SQLITE3) $(SQLITEDB)
	echo "Alerts"
	echo ------------------------------------------------
	echo 'select * from alerts_bulk;'| sqlite3 ${SQLITEDB}
	echo "Inserts"
	echo ------------------------------------------------
	echo "select * from attributes_insert_filter;"| sqlite3 ${SQLITEDB}


test-sqlite-udf:
	@echo Test with sqlite
	for file in $(sqlite_files); do \
		${PYTHON} udf/sqlite3_insert.py $(SQLITEDB) $${file};\
	done
	echo "Alerts"
	echo ------------------------------------------------
	echo 'select * from alerts_bulk;'| sqlite3 ${SQLITEDB}
	echo "Inserts"
	echo ------------------------------------------------
	echo "select * from attributes_insert_filter;"| sqlite3 ${SQLITEDB}


test-sqlite-update:
	@echo Update model
	$(PYTHON) create_ngsild_models.py $(SHACL) $(KNOWLEDGE) $(MODEL)
	cat $(OUTPUTDIR)/ngsild-models.sqlite | $(SQLITE3) $(SQLITEDB)
	sleep 1
	cat $(OUTPUTDIR)/shacl-validation.sqlite | $(SQLITE3) $(SQLITEDB)


test-kms:
	@echo Test different kms setups
	cd tests/sql-tests && bash tests.sh


disable-strimzi:
	kubectl --warnings-as-errors=false -n $(NAMESPACE) scale deployment -l "strimzi.io/name=my-cluster-entity-operator" --replicas=0


enable-strimzi:
	kubectl --warnings-as-errors=false -n $(NAMESPACE) scale deployment -l "strimzi.io/name=my-cluster-entity-operator" --replicas=1


flink-deploy: clean

	@echo deploy helm package
	sleep 30
	make helm
	make disable-strimzi || echo "Can fail"
	sleep 60
	kubectl --warnings-as-errors=false -n $(NAMESPACE) delete -f output/ngsild-kafka.yaml --ignore-not-found
	kubectl --warnings-as-errors=false -n $(NAMESPACE) delete -f output/rdf-kafka.yaml --ignore-not-found
	make enable-strimzi
	sleep 120
	cd ../helm && ./helmfile -f helmfile-shacl.yaml apply --skip-diff-on-install
	sleep 80
	kubectl --warnings-as-errors=false -n $(NAMESPACE) -l "app.kubernetes.io/instance"="kafka-connect" delete pod


flink-undeploy:
	@echo undeploy helm package
	cd ../helm && ./helmfile -f helmfile-shacl.yaml destroy
	sleep 30
	cd ../helm && ./helmfile -f helmfile-shacl.yaml destroy # undeploy a scnd time to make sure that there are no kafkatopics left
	sleep 40


test-flink-is-deployed:
	ln -fs ../../../../test/bats/lib tests/bats/lib || echo 'Bats framework not installed'
	cd tests/bats && bats test-shacl-flink-deployment
	rm tests/bats/lib


test-full-flink-deployment:
	@echo test deployment of helm package
	make helm
	make flink-deploy
	make flink-undeploy


test-flink-is-undeployed:
	@echo test undeployment of helm package
	ln -fs ../../../../test/bats/lib tests/bats/lib || echo 'Bats framework not installed'
	cd tests/bats && bats test-shacl-flink-undeploy
	rm tests/bats/lib

prepare-kms:
ifdef KMS_DIR
	@echo copy kms values from $(KMS_DIR)
	cd ../kms && cp $(KMS_DIR)/* .
else
	@echo No KMS_DIR defined, doing nothing
endif


ontology2kms:
	BASEURI=$$(yq r ../helm/common.yaml 'ontology.baseUri') && \
		if [ -z "$(ONTDEBUG)" ]; then rm -rf $(ONTDIR); wget -r --no-parent  --directory-prefix=$(ONTDIR) -nd -A ttl,jsonld $${BASEURI}; else \
		echo Not updating local ontolgoy directory; fi
	@for ontology in $(ONTOLOGIES) base; do \
		echo "Processing $${ontology}"; \
		entitiesfile=$(ONTDIR)/$${ontology}_entities.ttl; \
		knowledgefile=$(ONTDIR)/$${ontology}_knowledge.ttl; \
		shaclfile=$(ONTDIR)/$${ontology}_shacl.ttl; \
		if [ -f "$${entitiesfile}" ]; then ontpattern=$${ontpattern}" $${entitiesfile}"; fi; \
		if [ -f "$${knowledgefile}" ]; then ontpattern=$${ontpattern}" $${knowledgefile}"; fi; \
		if [ -f "$${shaclfile}" ]; then shaclpattern=$${shaclpattern}" $${shaclfile}"; fi; \
	done; \
	/bin/bash -O extglob -c 'echo creating knowledge.ttl with $${ontpattern} $(ONTDIR)/!(*_shacl.ttl|*.html|*.jsonld|*.txt); rdfpipe -i ttl -o ttl $${ontpattern} $(ONTDIR)/!(*_shacl.ttl|*.html|*.jsonld|*.txt) > ../kms/knowledge.ttl'; \
	echo creating shacl.ttl with $${shaclpattern}; rdfpipe -i ttl -o ttl $${shaclpattern} > ../kms/shacl.ttl

start-database-service:
	POD=$$(kubectl --warnings-as-errors=false -n $(NAMESPACE) get ep $(FLINK_DATABASE_SERVICE)   -o jsonpath='{.subsets[0].addresses[0].targetRef.name}') && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) port-forward pod/$${POD} $(FLINK_DATABASE_PORT):$(FLINK_DATABASE_PORT) & \
	echo "Waiting for port-forward to be ready..." && \
	for i in $$(seq 1 30); do \
		if nc -z localhost $(FLINK_DATABASE_PORT) 2>/dev/null; then \
			echo "Port-forward is ready on port $(FLINK_DATABASE_PORT)"; \
			break; \
		fi; \
		echo "Waiting for port-forward... ($$i/30)"; \
		sleep 1; \
	done

stop-database-service:
	killall -9 kubectl >/dev/null 2>&1 || echo "No database service found to stop"

submit-postgres-tables:
	@echo Create RDF table in database
	@FLINK_USER_SECRET=$$(kubectl --warnings-as-errors=false -n $(NAMESPACE) get secrets | grep $(FLINK_DATABASE_USER) | cut -d " " -f 1) && \
	echo usersecret $${FLINK_USER_SECRET} from $(FLINK_DATABASE_USER) which is transformed from $(FLINK_DATABASE_USER_NAME) && \
	PGUSER=$$(kubectl --warnings-as-errors=false -n $(NAMESPACE) get secret $${FLINK_USER_SECRET} -o go-template='{{index .data "username" | base64decode}}') && \
	echo "Connecting to database $(FLINK_DATABASE) as user $${PGUSER}" && \
	POD=$$(kubectl --warnings-as-errors=false -n $(NAMESPACE) get ep $(FLINK_DATABASE_SERVICE) -o jsonpath='{.subsets[0].addresses[0].targetRef.name}') && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) cp $(OUTPUTDIR)/rdf.postgres $${POD}:/tmp/rdf.postgres && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) cp $(OUTPUTDIR)/ngsild.postgres $${POD}:/tmp/ngsild.postgres && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) cp $(OUTPUTDIR)/shacl-constraints.postgres $${POD}:/tmp/shacl-constraints.postgres && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) exec $${POD} -- psql -U $${PGUSER} -d $(FLINK_DATABASE) -f /tmp/rdf.postgres && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) exec $${POD} -- psql -U $${PGUSER} -d $(FLINK_DATABASE) -f /tmp/ngsild.postgres && \
	kubectl --warnings-as-errors=false -n $(NAMESPACE) exec $${POD} -- psql -U $${PGUSER} -d $(FLINK_DATABASE) -f /tmp/shacl-constraints.postgres

clean:
	@rm -rf $(OUTPUTDIR)

.PHONY: clean
