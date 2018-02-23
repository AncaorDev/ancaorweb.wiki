``    function getModulosGenerales($idgrupo) {
    	$sql = "SELECT  m.id_modulo,
                        count(*) as contador,
                        m.nom_modulo,
                        m.categoria,
                      	m.logo,
                      	m.desc_beneficio,
                      	m.desc_uso,
                      	m.precio_modulo,
                		CASE WHEN mc.flg_activo = 1 AND mc.id_grupo IN(?) THEN 1
                                   		   ELSE 0
                		END AS chk
              FROM modulo m LEFT JOIN modulo_x_contrato mc ON (m.id_modulo = mc.id_modulo  AND mc.id_grupo IN(?))
              WHERE m.flg_activo = '".FLG_ACTIVO."' 
              GROUP BY  m.id_modulo,mc.flg_activo,mc.id_grupo
              ORDER BY categoria ASC, contador DESC, chk ASC";
    	$result = $this->db->query($sql, array($idgrupo, $idgrupo));
    	return $result->result_array();
    }``