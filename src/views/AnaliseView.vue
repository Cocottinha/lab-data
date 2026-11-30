<script>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import axios from 'axios';
import AnaliseProjeto from '@/components/AnaliseProjeto.vue';

export default {
    components:{
        AnaliseProjeto
    },
    props:['params'],
    setup(){
        const post = ref(null);
        const objetoAnalise = ref(null);
        const atributos = ref(null);
        const filePath = ref([]);
        const isLoading = ref(true)
        const idProjeto = ref(null);

        const route = useRoute();

        const getParams = async () => {
            const tecnicaParams = route.params.id.split('-');
            console.log("params",tecnicaParams);
            return tecnicaParams;
        };

        const getPost = async (projetoId) => {
            try {
                const response = await axios.get(`${process.env.VUE_APP_APIPROJETOS}/${projetoId}`, {
                    headers: {
                        'Accept': 'application/json',
                        'Content-Type': 'application/json; charset=utf-8',
                        'Authorization': `Bearer ${localStorage.getItem('auth-token')}`
                    }
                });
                return response;
            } catch (error) {
                console.error("Não foi possível recuperar o post!", error);
                return null;
            } finally{
                isLoading.value = false;
            }
        };
        const fetchData = async () => {
    const params = await getParams();

    idProjeto.value = params[0];
    console.log("idprojeto", idProjeto.value);

    post.value = await getPost(params[0]);
    console.log("post", post.value);

    if (post.value && post.value.status === 200) {
        const listaTipos = post.value.data?.tipo_analises ?? [];
        const tipoId = parseInt(params.at(-2), 10);
        const analiseId = parseInt(params.at(-1), 10);

        console.log("tipo_analises:", listaTipos, "tipoId:", tipoId, "analiseId:", analiseId);

        const tipoEncontrado = listaTipos.find(
            tipo => Number(tipo.Id_tipo_analise) === tipoId
        );

        if (!tipoEncontrado || !Array.isArray(tipoEncontrado.analises)) {
            console.warn("Tipo de análise não encontrado ou sem lista de análises:", tipoId);
            objetoAnalise.value = null;
            return;
        }

        objetoAnalise.value = tipoEncontrado.analises.find(
            analise => Number(analise.id_analise) === analiseId
        ) ?? null;

        if (objetoAnalise.value) {
            console.log("Objeto de análise encontrado:", objetoAnalise.value);
        } else {
            console.warn("Análise não encontrada para id_analise:", analiseId);
        }
    } else {
        console.log("Impossível recuperar os dados!");
    }
};

        onMounted(() => {
            fetchData();
        });

        return {
            objetoAnalise,
            filePath,
            atributos,
            isLoading,
            idProjeto
        };
    }
}

</script>

<template>
    <div v-if="isLoading">
        Loading...
    </div>
    <div v-else>
        <div v-if="objetoAnalise">
            <h1>{{item}}</h1>
            <br>
            <AnaliseProjeto :idProjeto="idProjeto" :attributes="objetoAnalise"/>
        </div>
    </div>
</template>