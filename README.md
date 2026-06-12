# CONHECA_O_BRASIL-Trabalho
'use client'
import { useEffect, useState } from 'react'
import Navbar from '@/components/Navbar'
import { supabase } from '@/lib/supabaseClient'

type Rank = {
  id: string
  username: string
  score: number
  total_questions: number
  created_at: string
}

export default function RankingPage() {
  const [rankings, setRankings] = useState<Rank[]>([])

  useEffect(() => {
    fetchRankings()

    const channel = supabase
      .channel('realtime-rankings')
      .on('postgres_changes', { event: 'INSERT', schema: 'public', table: 'rankings' }, () => {
        fetchRankings()
      })
      .subscribe()

    return () => { supabase.removeChannel(channel) }
  }, [])

  const fetchRankings = async () => {
    const { data } = await supabase
      .from('rankings')
      .select('*')
      .order('score', { ascending: false })
      .order('created_at', { ascending: true })
      .limit(20)
    
    if (data) setRankings(data)
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <Navbar />
      <main className="max-w-3xl mx-auto px-4 py-8">
        <div className="mb-8 text-center">
          <h1 className="text-3xl font-bold text-gray-900 tracking-tight">Ranking</h1>
          <p className="text-gray-500">Os melhores conhecedores do Brasil</p>
        </div>

        <div className="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden">
          <table className="w-full">
            <thead className="bg-gray-50 border-b border-gray-100">
              <tr>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">#</th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Usuário</th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Pontuação</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-gray-100">
              {rankings.map((rank, idx) => (
                <tr key={rank.id} className={idx < 3 ? 'bg-emerald-50/50' : ''}>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-bold text-gray-900">
                    {idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : idx + 1}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-800">
                    {rank.username || 'Anônimo'}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                    {rank.score}/{rank.total_questions}
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </main>
    </div>
  )
}
