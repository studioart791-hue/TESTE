[appcrm.txt](https://github.com/user-attachments/files/25873067/appcrm.txt)
import React, { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import { Search, Phone, MessageCircle, MapPin, User, CirclePlus, RefreshCw, Building2 } from "lucide-react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Badge } from "@/components/ui/badge";

/**
 * APP PRONTO - Cadastro de Clientes integrado ao Google Sheets via SheetDB
 *
 * COMO USAR:
 * 1) Crie uma planilha no Google Sheets com estas colunas na primeira linha:
 *    nome | telefone | cidade | status | empresa | observacoes
 *
 * 2) Conecte a planilha no SheetDB e copie a URL da API.
 *    Exemplo: https://sheetdb.io/api/v1/SEU_ID
 *
 * 3) Substitua o valor de API_URL abaixo.
 *
 * 4) Rode este projeto em React.
 */

const API_URL = "https://sheetdb.io/api/v1/7ae11gtwzh6fx";

function limparTelefone(numero) {
  return String(numero || "").replace(/\D/g, "");
}

function gerarLinkWhatsApp(numero, nome) {
  const telefone = limparTelefone(numero);
  const texto = encodeURIComponent(`Olá${nome ? `, ${nome}` : ""}! Tudo bem?`);
  return `https://wa.me/55${telefone}?text=${texto}`;
}

function statusVariant(status) {
  const valor = String(status || "").toLowerCase();
  if (valor.includes("ativo") || valor.includes("cliente")) return "default";
  if (valor.includes("novo") || valor.includes("lead")) return "secondary";
  if (valor.includes("pendente")) return "outline";
  return "secondary";
}

export default function App() {
  const [clientes, setClientes] = useState([]);
  const [busca, setBusca] = useState("");
  const [carregando, setCarregando] = useState(false);
  const [salvando, setSalvando] = useState(false);
  const [erro, setErro] = useState("");
  const [sucesso, setSucesso] = useState("");
  const [form, setForm] = useState({
    nome: "",
    telefone: "",
    cidade: "",
    status: "Lead",
    empresa: "",
    observacoes: "",
  });

  async function carregarClientes() {
    setCarregando(true);
    setErro("");

    try {
      const resposta = await fetch(API_URL);
      if (!resposta.ok) throw new Error("Não foi possível carregar os clientes.");
      const dados = await resposta.json();
      setClientes(Array.isArray(dados) ? dados : []);
    } catch (e) {
      setErro("Falha ao carregar dados. Verifique a URL da API e a conexão da planilha.");
    } finally {
      setCarregando(false);
    }
  }

  useEffect(() => {
    carregarClientes();
  }, []);

  const clientesFiltrados = useMemo(() => {
    const termo = busca.trim().toLowerCase();
    if (!termo) return clientes;

    return clientes.filter((cliente) =>
      [cliente.nome, cliente.telefone, cliente.cidade, cliente.status, cliente.empresa]
        .filter(Boolean)
        .some((campo) => String(campo).toLowerCase().includes(termo))
    );
  }, [busca, clientes]);

  function atualizarCampo(campo, valor) {
    setForm((prev) => ({ ...prev, [campo]: valor }));
  }

  async function salvarCliente(e) {
    e.preventDefault();
    setErro("");
    setSucesso("");

    if (!form.nome || !form.telefone || !form.cidade) {
      setErro("Preencha pelo menos nome, telefone e cidade.");
      return;
    }

    setSalvando(true);

    try {
      const payload = {
        data: [
          {
            nome: form.nome,
            telefone: form.telefone,
            cidade: form.cidade,
            status: form.status,
            empresa: form.empresa,
            observacoes: form.observacoes,
          },
        ],
      };

      const resposta = await fetch(API_URL, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(payload),
      });

      if (!resposta.ok) {
        throw new Error("Erro ao salvar.");
      }

      setForm({
        nome: "",
        telefone: "",
        cidade: "",
        status: "Lead",
        empresa: "",
        observacoes: "",
      });
      setSucesso("Cliente cadastrado com sucesso.");
      await carregarClientes();
    } catch (e) {
      setErro("Não foi possível salvar o cliente. Verifique se a API permite escrita.");
    } finally {
      setSalvando(false);
    }
  }

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8">
      <div className="mx-auto max-w-7xl space-y-6">
        <motion.div
          initial={{ opacity: 0, y: 16 }}
          animate={{ opacity: 1, y: 0 }}
          className="grid gap-4 md:grid-cols-[1.5fr_1fr]"
        >
          <Card className="rounded-2xl border-0 shadow-sm">
            <CardContent className="flex items-center gap-4 p-6">
              <div className="rounded-2xl bg-slate-900 p-3 text-white">
                <Building2 className="h-6 w-6" />
              </div>
              <div>
                <h1 className="text-2xl font-bold tracking-tight text-slate-900 md:text-3xl">
                  Cadastro de Clientes
                </h1>
                <p className="text-sm text-slate-500 md:text-base">
                  App integrado ao Google Sheets com consulta rápida e botão de WhatsApp.
                </p>
              </div>
            </CardContent>
          </Card>

          <Card className="rounded-2xl border-0 shadow-sm">
            <CardContent className="grid grid-cols-2 gap-4 p-6">
              <div>
                <p className="text-sm text-slate-500">Total de clientes</p>
                <p className="text-2xl font-bold text-slate-900">{clientes.length}</p>
              </div>
              <div>
                <p className="text-sm text-slate-500">Resultados</p>
                <p className="text-2xl font-bold text-slate-900">{clientesFiltrados.length}</p>
              </div>
            </CardContent>
          </Card>
        </motion.div>

        <div className="grid gap-6 xl:grid-cols-[420px_1fr]">
          <motion.div initial={{ opacity: 0, x: -16 }} animate={{ opacity: 1, x: 0 }}>
            <Card className="rounded-2xl border-0 shadow-sm">
              <CardHeader>
                <CardTitle className="flex items-center gap-2 text-slate-900">
                  <CirclePlus className="h-5 w-5" />
                  Novo cliente
                </CardTitle>
              </CardHeader>
              <CardContent>
                <form onSubmit={salvarCliente} className="space-y-4">
                  <div className="space-y-2">
                    <label className="text-sm font-medium text-slate-700">Nome</label>
                    <Input
                      value={form.nome}
                      onChange={(e) => atualizarCampo("nome", e.target.value)}
                      placeholder="Nome do cliente"
                    />
                  </div>

                  <div className="space-y-2">
                    <label className="text-sm font-medium text-slate-700">Telefone</label>
                    <Input
                      value={form.telefone}
                      onChange={(e) => atualizarCampo("telefone", e.target.value)}
                      placeholder="(75) 99999-9999"
                    />
                  </div>

                  <div className="grid grid-cols-2 gap-4">
                    <div className="space-y-2">
                      <label className="text-sm font-medium text-slate-700">Cidade</label>
                      <Input
                        value={form.cidade}
                        onChange={(e) => atualizarCampo("cidade", e.target.value)}
                        placeholder="Alagoinhas"
                      />
                    </div>

                    <div className="space-y-2">
                      <label className="text-sm font-medium text-slate-700">Status</label>
                      <Input
                        value={form.status}
                        onChange={(e) => atualizarCampo("status", e.target.value)}
                        placeholder="Lead"
                      />
                    </div>
                  </div>

                  <div className="space-y-2">
                    <label className="text-sm font-medium text-slate-700">Empresa</label>
                    <Input
                      value={form.empresa}
                      onChange={(e) => atualizarCampo("empresa", e.target.value)}
                      placeholder="Nome da empresa"
                    />
                  </div>

                  <div className="space-y-2">
                    <label className="text-sm font-medium text-slate-700">Observações</label>
                    <textarea
                      value={form.observacoes}
                      onChange={(e) => atualizarCampo("observacoes", e.target.value)}
                      placeholder="Anotações comerciais, origem do lead, necessidade do cliente..."
                      className="min-h-[110px] w-full rounded-xl border border-slate-200 px-3 py-2 text-sm outline-none transition focus:border-slate-400"
                    />
                  </div>

                  {erro ? (
                    <div className="rounded-xl border border-red-200 bg-red-50 px-3 py-2 text-sm text-red-700">
                      {erro}
                    </div>
                  ) : null}

                  {sucesso ? (
                    <div className="rounded-xl border border-emerald-200 bg-emerald-50 px-3 py-2 text-sm text-emerald-700">
                      {sucesso}
                    </div>
                  ) : null}

                  <Button type="submit" disabled={salvando} className="w-full rounded-xl">
                    {salvando ? "Salvando..." : "Cadastrar cliente"}
                  </Button>
                </form>
              </CardContent>
            </Card>
          </motion.div>

          <motion.div initial={{ opacity: 0, x: 16 }} animate={{ opacity: 1, x: 0 }} className="space-y-6">
            <Card className="rounded-2xl border-0 shadow-sm">
              <CardContent className="flex flex-col gap-3 p-4 md:flex-row md:items-center md:justify-between md:p-6">
                <div className="relative w-full md:max-w-md">
                  <Search className="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" />
                  <Input
                    value={busca}
                    onChange={(e) => setBusca(e.target.value)}
                    placeholder="Buscar por nome, telefone, cidade ou empresa"
                    className="pl-9"
                  />
                </div>

                <Button variant="outline" onClick={carregarClientes} className="rounded-xl">
                  <RefreshCw className="mr-2 h-4 w-4" />
                  Atualizar
                </Button>
              </CardContent>
            </Card>

            <div className="grid gap-4 md:grid-cols-2 2xl:grid-cols-3">
              {carregando ? (
                <Card className="rounded-2xl border-0 shadow-sm md:col-span-2 2xl:col-span-3">
                  <CardContent className="p-6 text-sm text-slate-500">Carregando clientes...</CardContent>
                </Card>
              ) : clientesFiltrados.length === 0 ? (
                <Card className="rounded-2xl border-0 shadow-sm md:col-span-2 2xl:col-span-3">
                  <CardContent className="p-6 text-sm text-slate-500">
                    Nenhum cliente encontrado.
                  </CardContent>
                </Card>
              ) : (
                clientesFiltrados.map((cliente, index) => (
                  <motion.div
                    key={`${cliente.nome}-${cliente.telefone}-${index}`}
                    initial={{ opacity: 0, y: 12 }}
                    animate={{ opacity: 1, y: 0 }}
                    transition={{ delay: index * 0.03 }}
                  >
                    <Card className="h-full rounded-2xl border-0 shadow-sm transition hover:-translate-y-0.5 hover:shadow-md">
                      <CardContent className="space-y-4 p-5">
                        <div className="flex items-start justify-between gap-3">
                          <div>
                            <h3 className="text-lg font-semibold text-slate-900">{cliente.nome || "Sem nome"}</h3>
                            <p className="text-sm text-slate-500">{cliente.empresa || "Sem empresa informada"}</p>
                          </div>
                          <Badge variant={statusVariant(cliente.status)}>{cliente.status || "Sem status"}</Badge>
                        </div>

                        <div className="space-y-2 text-sm text-slate-600">
                          <div className="flex items-center gap-2">
                            <Phone className="h-4 w-4" />
                            <span>{cliente.telefone || "Não informado"}</span>
                          </div>
                          <div className="flex items-center gap-2">
                            <MapPin className="h-4 w-4" />
                            <span>{cliente.cidade || "Não informada"}</span>
                          </div>
                          <div className="flex items-start gap-2">
                            <User className="mt-0.5 h-4 w-4" />
                            <span>{cliente.observacoes || "Sem observações cadastradas."}</span>
                          </div>
                        </div>

                        <div className="flex gap-2 pt-2">
                          <a
                            href={gerarLinkWhatsApp(cliente.telefone, cliente.nome)}
                            target="_blank"
                            rel="noreferrer"
                            className="flex-1"
                          >
                            <Button className="w-full rounded-xl">
                              <MessageCircle className="mr-2 h-4 w-4" />
                              WhatsApp
                            </Button>
                          </a>
                        </div>
                      </CardContent>
                    </Card>
                  </motion.div>
                ))
              )}
            </div>
          </motion.div>
        </div>
      </div>
    </div>
  );
}
